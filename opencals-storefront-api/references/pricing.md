# Pricing rules: slot prices, price schedule, line adjustments

Merchants can set **pricing rules** that change a service's price at certain
times: off-peak mornings at £100/h instead of £150/h, +10 % over the holidays,
£10 off weekend bookings. **The cart always prices the booking with the rules**,
so checkout, the payment and the order are correct without any client work.
Never compute a price in the app. What follows is only for *showing* prices
before the cart.

The public API returns prices and the merchant's **customer labels** ("Off-peak")
only, never a rule's internal name, id or targets.

> SDK: `includePrice`, `price`, `getPriceSchedule`, `adjustedUnitPrice` and
> `priceAdjustments` need SDK 0.5.0 or newer. On an older SDK, call the REST
> endpoints directly (or regenerate the SDK against the current API spec).
>
> **Which SDK version decides what line prices mean.** SDK 0.5.0+ sends
> `X-Api-Version: 2` (the three line prices below). Before 0.5.0 the SDK sends
> `X-Api-Version: 1`: `originalUnitPrice` is the price after rules and there is
> no `adjustedUnitPrice`. Check `package.json` before reading line prices.

## Slot prices: `includePrice=true`

Supported on `GET /storefront/products/{productId}/current-availabilities` and
`GET /storefront/products/{productId}/nearest-availability`. **Not** on
`current-availability-ranges` (one range spans many start times with different
prices).

```ts
const { data: slots } = await ProductService.getCurrentAvailabilities({
  path: { productId },
  query: { date, timezone, includePrice: true },
  throwOnError: true,
});
```

Each slot gains `price` (absent, not null, when `includePrice` isn't sent):

```ts
type SlotPrice = {
  amount: number;          // price for ONE attendee over the slot's length; lowest across candidates
  maxAmount: number | null; // highest when the free staff × locations price it differently, else null
  baseAmount: number;      // catalog price over the same length, before rules
  currency: string;        // ISO 4217
  labels: string[];        // customer labels of the rules behind `amount`; may be empty
};
```

Display rules:
- Show the price only when `amount !== baseAmount`.
- `maxAmount !== null` → show "from {amount}". When the customer doesn't pick
  a staff member/location, the server may assign a dearer one; the cart shows
  the exact price before payment.
- Per attendee: multiply by `numberOfAttendees` for a group estimate.
- Slot prices are an estimate for display. The cart re-prices when the item is
  added, with the rules in force then.

## Price schedule

`GET /storefront/products/{productId}/price-schedule?from=YYYY-MM-DD&to=YYYY-MM-DD`
(SDK: `ProductService.getPriceSchedule`). For legends ("Off-peak £100/h,
weekdays 08:00–10:00") and price calendars.

Query:
- `from`, `to`: local dates, both included, **at most 31 days** (400 on `to` otherwise).
- `locationId`, `staffMemberId` (optional): price at that location / with that
  staff member. Without them, rules limited to some locations or staff are left out.
  Unknown ids → 404.
- `timezone` (optional, IANA): the timezone `from`/`to` are read in; defaults
  to the service's booking timezone.

```ts
type PriceSchedule = {
  currency: string;
  baseDurationSeconds: number; // the billing unit
  basePrice: number;           // catalog price per attendee for one base duration
  basePricePerHour: number;
  timezone: string;
  segments: Array<{
    from: string;              // ISO, UTC, inclusive
    to: string;                // ISO, UTC, exclusive
    mode: 'PRO_RATA' | 'WHOLE_BOOKING';
    ratePerHour: number | null;     // null when a per-booking price applies instead
    pricePerBooking: number | null; // price of a one-base-unit booking starting in the stretch
    labels: string[];
  }>;
};
```

Only stretches where the price **differs** from the base are listed; gaps run
at the base price. `PRO_RATA`: the minutes of a booking inside the stretch pay
its rate. `WHOLE_BOOKING`: a booking that *starts* inside the stretch pays it for
its whole length. The response is catalog-cached and refreshes when the
merchant edits a rule.

## Lines: three unit prices and `priceAdjustments`

Cart, checkout, order and appointment lines (and their add-on lines) carry, per
attendee, with `X-Api-Version: 2` (SDK 0.5.0+):

```ts
originalUnitPrice: number;   // catalog price, as the merchant set it (the "was" price)
adjustedUnitPrice: number;   // after pricing rules, before discounts; = originalUnitPrice when no rule applied
discountedUnitPrice: number; // after discounts (approximate; line totals are exact)
priceAdjustments: Array<{ label: string | null; amount: number }>; // whole-line share per rule; [] when none
```

Add-on lines are never priced by rules: their `adjustedUnitPrice` always equals
`originalUnitPrice`, and they have no `priceAdjustments`. `catalogUnitPrice` is
gone (it never shipped in a released SDK): use `originalUnitPrice`.

**Total from `adjustedUnitPrice`** (or `discountedUnitPrice` after discounts),
never from `originalUnitPrice`: that is the catalog price and overstates a line
a rule made cheaper. Better still, show the API's totals: `originalSubtotal`,
`totalDiscount`, `discountedSubtotal`, `discountedTotal` already include rules
and discounts, and are the same in both versions.

"Was £150, now £100": compare original and adjusted.

```ts
const changed = item.adjustedUnitPrice !== item.originalUnitPrice;
const price = changed
  ? `was ${fmt(item.originalUnitPrice)}, now ${fmt(item.adjustedUnitPrice)}`
  : fmt(item.adjustedUnitPrice);
// labels for "Off-peak −£50": item.priceAdjustments
```

Example: 2 h from 09:00 on a £150/h service with off-peak £100/h until 10:00:
`quantity: 2, originalUnitPrice: 150, adjustedUnitPrice: 125,
priceAdjustments: [{ label: 'Off-peak', amount: -50 }]`.

With `X-Api-Version: 1` (SDK before 0.5.0) the same line reads
`originalUnitPrice: 125` (after rules), no `adjustedUnitPrice`, and the same
`priceAdjustments`; there is no catalog price on the line. Totals from
`originalUnitPrice` are correct in v1 only. A site on 0.5.0 that needs time to
migrate can send `headers: { 'X-Api-Version': '1' }` per call or
`client.setConfig({ headers: { 'X-Api-Version': '1' } })`, but the SDK's types
describe v2.

The unit price is rounded to the minor unit and the line is unit × quantity, so
a booking that crosses a window edge can be a penny off the exact sum (£174.99
for £175). Don't "fix" it client-side; show the API's numbers.

Rule edits never change a line already in a cart or an order.

## Reschedule and price

See `reschedule-cancel.md`. In short: a same-length move to a differently
priced time re-prices the order (difference in `dueToPay` / `dueToRefund`, no
payment taken), and a booking still in an unpaid cart is refused with
`400 APPOINTMENT_IN_CART`.

## Not priced by rules

Add-ons (flat prices), orders paid through Shopify's checkout, and orders
synced to Shopify on reschedule (they keep their price).

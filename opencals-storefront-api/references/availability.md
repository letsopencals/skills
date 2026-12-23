# Availability

Two endpoints, one per product. Both take `productId` in `path`; everything else
in `query`. **All returned dates/times are UTC.**

## `getCurrentAvailabilities` — exact bookable slots for a date

Use this to show the time slots a customer can actually book on a given day.

```ts
import { ProductService } from '@opencals/storefront-sdk';

const { data: slots } = await ProductService.getCurrentAvailabilities({
  path: { productId },
  query: {
    date,                    // required, 'YYYY-MM-DD'
    timezone,                // optional (e.g. 'Europe/London') — aligns slots to the local day
    locationId,              // optional
    staffMemberId,           // optional
    duration,                // optional, seconds AS A STRING (see below)
    excludeAppointmentId,    // optional, for rescheduling (see reschedule-cancel.md)
    includePrice,            // optional, true → each slot gets `price` (see pricing.md)
  },
});
```

Returns `CurrentAvailabilitySlot[]`:

```ts
type CurrentAvailabilitySlot = {
  productId: string;
  fromDate: string;   // 'YYYY-MM-DD' (UTC)
  fromTime: string;   // 'HH:MM:SS' (UTC)
  toDate: string;     // 'YYYY-MM-DD' (UTC)
  toTime: string;     // 'HH:MM:SS' (UTC)
  // + attendees / maxAttendees for group products, staffMemberIds[] / locationIds[]
  price?: SlotPrice;  // only with includePrice=true: { amount, maxAmount, baseAmount, currency, labels }
};
```

When the merchant uses **pricing rules** (off-peak/peak/seasonal prices), send
`includePrice: true` to show each slot's price, and use
`GET /storefront/products/{productId}/price-schedule` for a price legend. Both
are display-only; the cart prices the booking. Details: `pricing.md`.

## `getCurrentAvailabilitiesMerged` — broad ranges for calendar highlighting

Returns merged availability **windows** across the horizon (not individual
slots). Use it to highlight which dates have any availability, then call
`getCurrentAvailabilities` for the day the customer picks. `date` is optional —
omit it to get the full horizon.

```ts
const { data: ranges } = await ProductService.getCurrentAvailabilitiesMerged({
  path: { productId },
  query: { locationId, staffMemberId, timezone, duration }, // all optional; date optional too
});
```

Ranges are UTC and are **not** limited to one day: on a continuous (24/7)
schedule a single range can run for weeks, cut only by existing bookings. Two
ranges can touch at a 1-second seam (`23:59:59` → `00:00:00`); merge ranges
that are within a second of each other before checking containment.

`getCurrentAvailabilitiesMerged` does **not** take `excludeAppointmentId` or
`includePrice` (one range spans start times with different prices). When
rescheduling against ranges, add the appointment's own `[from, to]` back into the
ranges on the client (the reschedule endpoint itself excludes the appointment
when it validates).

Endpoints:
- `GET /storefront/products/{productId}/current-availabilities`
- `GET /storefront/products/{productId}/current-availability-ranges`

## The `duration` param (duration-aware slots)

`duration` is a **string of seconds**. When set, both endpoints return only the
windows/slots long enough to fit that booking length; when omitted, the product's
**base duration** is used. This is how a variable-length product (see
`custom-duration.md`) shows the right slots for a 60- vs 90-minute booking:

```ts
// 90-minute slots for a court that has a 30-minute base:
query: { date, timezone, duration: String(90 * 60) } // '5400'
```

Ranges shorter than the requested duration are dropped.

## `excludeAppointmentId` (rescheduling)

When fetching availability to **reschedule** an existing appointment, pass its id
as `excludeAppointmentId` so the slot it currently occupies isn't reported as
busy — otherwise the customer can't rebook their own time. Details and the full
reschedule flow: `reschedule-cancel.md`.

## Grid UIs (units × time): read ranges once per unit, don't invent a batch call

There is no multi-product availability endpoint. To paint a "courts × time" (or
"rooms × time") grid, **don't** fan out `getCurrentAvailabilities` per product per
date from the browser, because switching days then multiplies requests. Instead,
on the server, call `getCurrentAvailabilitiesMerged` **once per product with no
`date`**. It returns that product's free ranges for the whole booking horizon. Cache
each product's result briefly (about 60 s), invalidate it after a booking, cancel or
reschedule, and return the ranges for one location in a single response. A cell is
available iff one range covers `[t, t + length]`, so day, length and view changes are
computed on the client with no further calls. This is the VOLT template's
strategy, with one route per club. See the `opencals-build-booking-site` skill's
`references/resource-booking.md` ("Availability strategy for a club").

Use per-date `getCurrentAvailabilities` only when you need exact slot starts for a
single product (e.g. a staffed service). Either way, wrap fan-out calls in the
retry helper from `rate-limiting.md` and limit concurrency to 2–3.

## Multi-day rentals — ranges + client-side fit

For products booked by the day (base `duration: 86400`, `allowCustomDuration`,
continuous schedule — see `custom-duration.md`), don't page through days of
slots. Fetch the merged ranges once, **without** `duration`, and decide on the
client whether the chosen span fits inside one range:

```ts
const { data: ranges } = await ProductService.getCurrentAvailabilitiesMerged({
  path: { productId },
  query: { timezone: 'Asia/Dubai', locationId },
  throwOnError: true,
});
const start = Date.parse(`${slot.fromDate}T${slot.fromTime}Z`);
const end = Date.parse(`${slot.toDate}T${slot.toTime}Z`);
const fits = mergeRanges(ranges).some((r) => r.start <= start && r.end >= end);
```

The server re-validates the whole span on `AppointmentService.create`, so still
handle a rejection (dates taken meanwhile) by refetching. Worked example:
`template-noir` (`lib/rental.ts`); for nightly stays with fixed check-in and
check-out (slot = check-in date at `fixedStartTime` → check-out date at
`fixedEndTime`), `template-bali-villas` (`lib/stay.ts`). Pattern: the
`opencals-build-booking-site` skill's `references/rentals-multi-day.md`.

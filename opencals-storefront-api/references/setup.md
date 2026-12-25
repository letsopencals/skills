# Setup, services & error handling

## Initialise once

`setupOpencals` configures a single global client. Call it once (a side-effect
import is the cleanest pattern) and import service classes anywhere afterwards.

```ts
// lib/opencals.ts
import { setupOpencals } from '@opencals/storefront-sdk';
import { nextBuyerIp } from '@opencals/storefront-sdk/next'; // Next.js only

setupOpencals({
  baseUrl: process.env.OPENCALS_API_URL ?? 'https://api.opencals.com',
  apiKey: process.env.OPENCALS_API_KEY, // private storefront key: spk_…
  buyerIp: nextBuyerIp, // forwards each visitor's IP on mutations (SDK 0.3.19+)
  logging: process.env.NODE_ENV === 'development',
  // throwOnError: true, // see the gotcha below
});
```

```ts
// any server file that calls the API:
import '@/lib/opencals';
import { ProductService } from '@opencals/storefront-sdk';
```

There is one key setting; the kind of key depends on where the code runs. Both
are generated in the Opencals dashboard, are scoped to one store, and authorise
read + booking operations:

- **Server code** (the normal case for a booking site): a **private storefront
  key** (`spk_…`). It's secret: keep it in server code, never in a browser bundle
  (the API doesn't block it there, but anyone could read it). With `buyerIp` the API rate-limits sign-ups, logins and emails per visitor
  instead of per server. `nextBuyerIp` reads `x-real-ip` / `x-forwarded-for`
  (set by Vercel) and only forwards on mutations, so cached pages stay static.
  Outside Next.js, pass your own `buyerIp: ({ method, url }) => ip`.
- **Browser code** (widgets): a **public storefront key** (`sfk_…`) restricted to
  your domains with allowed origins. `buyerIp` does nothing with it.

Customer-account calls additionally need the customer's bearer token (see
`auth-self-service.md`).

## Service classes (import the class, call the static method)

The SDK is class-based; every operation is a static method whose name is the
operationId. Method arguments are a single options object with `path`, `query`,
`body` and `headers` as needed.

| Class | Selected methods |
|-------|------------------|
| `ProductService` | `list`, `get`, `getBySlug`, `getByExternalId`, `getByExternalVariantId`, `getCurrentAvailabilities`, `getCurrentAvailabilitiesMerged`, `getNearestAvailability`, `listAddOns`, `listAddOnsBySlug` |
| `CartService` | `createOrGet`, `get`, `addItem`, `removeItem`, `addAddOn`, `removeAddOn`, `updateAddOnQuantity`, `applyCode`, `removeCode`, `extendExpiration` |
| `AppointmentService` | `create`, `list`, `find`, `findByExternalOrderName`, `reschedule`, `cancel`, `feedback`, `addGuest`, `removeGuest`, `getBookingPreferences` |
| `CheckoutService` | `start`, `saveCustomer`, `saveAnswers`, `getCartQuestions`, `submit` |
| `AuthService` | `signIn`, `signUp`, `oauth`, `refresh`, `requestLoginCode`, `verifyLoginCode`, `requestEmailVerification`, `verifyEmail`, `requestPasswordReset`, `resetPassword`, `resolveLink` |
| `SelfService` | `getProfile`, `updateProfile`, `changePassword`, `getMarketingConsent`, `updateMarketingConsent` |
| `OrderService` | `list`, `find` |
| `PaymentService` | `getAvailableProviders`, `getSettings` |
| `StoreService` | `getStorePublicSettings` |
| `LocationService` | `list`, `get`, `getBySlug` |
| `StaffMemberService` | `list`, `getBySlug` |
| `ProductCollectionService` | `list`, `getBySlug` |
| `AddonService` | `list`, `get`, `getBySlug` |
| `InvoiceService` | `list` |
| `FeedbackQuestionService` / `CheckoutQuestionService` | `listTranslations` |
| `CustomerUploadService` | `presign` |
| `ImageService` | `get` |

This table is a map, not the contract — confirm exact argument shapes in the
generated `.d.ts` before calling a method you haven't used here.

## API version header

The public API is versioned via the `X-Api-Version` header (`1` or `2`). SDK
0.5.0+ sends `X-Api-Version: 2`; earlier SDKs send `1`. The versions differ only
in line unit prices: v2 has `originalUnitPrice` (catalog), `adjustedUnitPrice`
(after pricing rules) and `discountedUnitPrice`; v1 has `originalUnitPrice` as
the price after rules and no `adjustedUnitPrice` (see `pricing.md`). If you call
the API without the SDK (raw fetch, another language), you **must** send this
header (send `2`) or the versioned controllers return an error.

To pin v1 on SDK 0.5.0+ while migrating, override per call
(`headers: { 'X-Api-Version': '1' }`) or for the client
(`client.setConfig({ headers: { 'X-Api-Version': '1' } })`, with the client
`setupOpencals` returns). The SDK's types still describe v2.

## Error handling — `OpencalsApiError`

By default the SDK **returns** errors in the result object rather than throwing:

```ts
const { data, error } = await ProductService.list();
if (error) { /* handle */ }
```

If you prefer exceptions, set `throwOnError: true` in `setupOpencals`. Then
non-2xx responses throw `OpencalsApiError`, which carries the backend status
code and field-level validation details, plus (SDK 0.3.20+) `err.code` (a
machine-readable reason such as `CART_EXPIRED`) and `err.body` (the parsed error
body with extra fields, e.g. `orderId`).

```ts
import { OpencalsApiError } from '@opencals/storefront-sdk';

try {
  await AppointmentService.create({ body });
} catch (err) {
  if (err instanceof OpencalsApiError) {
    // err.status, err.body — preserve them; don't collapse into a generic 500
  }
  throw err;
}
```

### `throwOnError` gotcha

If you rely on `try/catch` but forget `throwOnError: true`, the SDK will
**swallow** HTTP errors — `data` is `undefined`, no exception is thrown, and you
get confusing "undefined" downstream instead of the real 4xx. Either always
check `{ data, error }`, or set `throwOnError: true` once at setup and use
`try/catch` everywhere. Pick one convention per codebase.

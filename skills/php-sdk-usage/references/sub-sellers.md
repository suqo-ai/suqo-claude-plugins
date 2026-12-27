# Sub-sellers

`$suqo->subSellers` — eight operations: `list`, `autoPaging`, `register`,
`requestConsent`, `verifyConsent`, `resubmitKyc`, `retrieveMdr`, `updateMdr`.
Signatures in `api-surface.md`.

The businesses your account acts for: ones you registered, and ones already
on SUQO that gave you consent. A business can have several parents; each
parent sees only the customers, subscriptions and other records it created
while acting for that business. To act as one once you have its `id`, see
`SuqoClient::withAccount()` in `client-setup.md`.

Every call here needs your own KYC verified (`KycRequiredError` otherwise),
and every call throws `SuqoConfigError`, before any request, on a client
built with `withAccount()` — only the key's own account manages sub-sellers.

## The record

`Suqo\Model\SubSeller` — `id` (a prefixed `usr_…` public id), `email`,
`legalBusinessName`, `createdAt` (`?string`), `kyc` (`?SubSellerKyc`), plus
`toArray()`.

`Suqo\Model\SubSellerKyc` — `status`, `rejectionReason`, `resubmittedAt`,
`verifiedAt` (`?string`):

| `status` | Meaning |
| --- | --- |
| `KYC_INCOMPLETE` | Not fully submitted yet — for example, registered without a tax document. |
| `KYC_VERIFICATION_PENDING` | Under review. Billing endpoints are blocked until it is approved. |
| `KYC_VERIFIED` | Approved. |
| `KYC_RE_VERIFICATION` | Rejected; `rejectionReason` (plain text) says why. |

`status` stays a plain string so a value added server-side needs no SDK
release. `rejectionReason` is `null` unless the status is
`KYC_RE_VERIFICATION`.

On sandbox nobody reviews KYC, so a submitted one reads `KYC_VERIFIED`
straight away, with `verifiedAt` `null`.

## Listing

```php
foreach ($suqo->subSellers->autoPaging() as $sub) {
    echo $sub->id, ' ', $sub->email, ' ', $sub->kyc?->status ?? '-', PHP_EOL;

    if ($sub->kyc?->rejectionReason !== null) {
        echo '  rejected: ', $sub->kyc->rejectionReason, PHP_EOL;
    }
}
```

`list()`/`autoPaging()` take the same `page`/`pageSize`/`cancellation`
parameters as every other paginated resource — see `products.md`. Newest
first, 20 per page by default and 100 at most. Deactivated sub-sellers are
left out.

## Registering a business

```php
use Suqo\Model\SubSellerRegistration;
use Suqo\Params\RegisterSubSellerParams;

$result = $suqo->subSellers->register(new RegisterSubSellerParams(
    email: 'tea@example.com',
    legalBusinessName: 'Himalayan Tea Pvt. Ltd.',
    contactPersonName: 'Sita Sharma',
    businessAddress: 'Ilam, Koshi',
    registrationDocument: new SplFileInfo('/srv/kyc/pan.pdf'),
    taxDocumentType: 'pan',
    number: '123456789',
));

if ($result->result === SubSellerRegistration::CONSENT_REQUESTED) {
    // Already on SUQO — ask the business for the code, then verifyConsent().
} else {
    $shop = $suqo->withAccount($result->subSeller->id);
}
```

Sent as `multipart/form-data`. Creates the business under your account and
submits its KYC in one call; the business is emailed an invitation to set a
password so it can see its KYC and resubmit it itself.

`taxDocumentType` (`pan` or `vat`) and `number` are optional — with them the
KYC starts at `KYC_VERIFICATION_PENDING`, without them it stays
`KYC_INCOMPLETE` until [`resubmitKyc`](#resubmitting-kyc) sends them. Either
way, billing endpoints stay blocked until SUQO approves it.

If the email already holds a SUQO account, nothing is created and the API
answers 202 instead — it asks that business for consent. `$result->result`
says which happened:

| `result` | Set | Meaning |
| --- | --- | --- |
| `SubSellerRegistration::CREATED` (`'created'`) | `subSeller` | The new business. |
| `SubSellerRegistration::CONSENT_REQUESTED` (`'consent_requested'`) | `consentId`, `detail` | Already on SUQO — get the code from the business, then call [`verifyConsent`](#consent-from-an-existing-business). |

The two `result` strings are SDK values, never wire values — `toArray()`
returns the body exactly as the API sent it.

A file (`registrationDocument`, `businessLogo`) is an `UploadFile`: an
`SplFileInfo`, or `['filename' => 'pan.pdf', 'content' => $bytes]`. The
extension must match the content, because the API checks the file's leading
bytes. PDF, PNG, JPEG or WebP, at most 20 MB.

**Throws**: `SuqoConfigError` before any request when a file can't be read;
`ValidationError` (400) on a rejected field, or when you already act for the
account that holds this email; `RateLimitError` (429) past the registration
limit — 10 an hour by default, shared with `requestConsent` and
`resubmitKyc`.

## Consent from an existing business

```php
use Suqo\Params\VerifySubSellerConsentParams;

$consent = $suqo->subSellers->requestConsent('tea@example.com');
// …the business reads you the code…
$sub = $suqo->subSellers->verifyConsent(
    $consent->consentId,
    new VerifySubSellerConsentParams(code: '482913'),
);
```

`requestConsent(string $email)` is the same registration route sent with
only an email, for a business you already know is on SUQO — not an API
operation of its own, so it is a named SDK method rather than a raw wire
shape. If the email belongs to a business, a one-time code goes to its
registered email; the answer is identical whether or not a code went out, so
it cannot be used to discover accounts. Returns `SubSellerConsent`
(`consentId` — `con_…` — and `detail`). An email with no account behind it
counts as a registration missing its KYC fields and is refused with 400.

`verifyConsent($consentId, $params)` sends the code the business gave you.
On success you act for the business — the business is told you were added —
and it is returned as a `SubSeller`. A consent allows 5 wrong tries and lasts
10 minutes; every failure (wrong, expired or reused code, unknown
`consentId`) is the same 400, on `fieldErrors['code']`. Rate-limited per
account, 20 an hour by default.

## Resubmitting KYC

```php
use Suqo\Params\ResubmitSubSellerKycParams;

$sub = $suqo->subSellers->resubmitKyc('usr_8c1d2e3f4', new ResubmitSubSellerKycParams(
    registrationDocument: new SplFileInfo('/srv/kyc/pan-clear.pdf'),
));
```

`PATCH /api/v1/sub-sellers/{id}/kyc/`, as `multipart/form-data`. Sends the
KYC again for a sub-seller you act for. Only works while the KYC is
`KYC_RE_VERIFICATION` or `KYC_INCOMPLETE`, and then moves it to
`KYC_VERIFICATION_PENDING` for every parent. Any active parent of the
business can call it, and from then on only that parent gets the KYC
notices and `kyc.status_changed` webhooks; the business's other parents get
none.

Only the fields you set are sent, and at least one is required: an empty
`ResubmitSubSellerKycParams` throws `SuqoConfigError` before any request.

**Throws**: `ValidationError` (400) on a rejected field, or a KYC that is
under review or verified; `NotFoundError` (404) when the id isn't one of your
active sub-sellers; `RateLimitError` (429) past the shared registration
limit.

## Your MDR on a sub-seller's BYOP payments

Added in 2.0.0. `retrieveMdr`/`updateMdr` read and set your MDR (merchant
discount rate) on one sub-seller's BYOP payments — what you charge it on top
of SUQO's own fee, invoiced to it monthly (see `fee-invoices.md`).

```php
use Suqo\Params\UpdateSubSellerMdrParams;

$mdr = $suqo->subSellers->retrieveMdr('usr_8c1d2e3f4');

echo $mdr->mdrType === null ? 'no MDR' : "{$mdr->mdrType} {$mdr->mdrValue}", PHP_EOL;

$suqo->subSellers->updateMdr('usr_8c1d2e3f4', new UpdateSubSellerMdrParams(mdrType: 'percent', mdrValue: '2.50'));
$suqo->subSellers->updateMdr('usr_8c1d2e3f4', new UpdateSubSellerMdrParams(mdrValue: '3.00')); // type unchanged
$suqo->subSellers->updateMdr('usr_8c1d2e3f4', UpdateSubSellerMdrParams::clear());
```

`SubSellerMdr` — `mdrType` (`percent`, or `fixed` in NPR per payment) and
`mdrValue` (a decimal string). Both are `null` when no MDR is set, and then
you get nothing on that sub-seller's payments.

`updateMdr()` is a partial update: only the fields you set are sent. The
saved MDR must end up with both fields set, or both `null` — to set one from
nothing, send both; to remove it, use `UpdateSubSellerMdrParams::clear()`,
which sends both as `null`. `mdrType` must match the SUQO fee type on that
sub-seller, and a `percent` value is at most 100. A change applies to later
payments only; fees already recorded keep their MDR. `updateMdr()` throws
`SuqoConfigError` before any request when `$params` sets nothing.

**Throws** (both): `NotFoundError` (404) — a business you don't act for, or
one that is deactivated; `KycRequiredError` (403) while your own KYC isn't
verified. `updateMdr()` also throws `ValidationError` (400) — keyed on
`mdr_type` or `mdr_value`, or under `non_field_errors` for the pair and 100%
rules. Only `retrieveMdr` is retried.

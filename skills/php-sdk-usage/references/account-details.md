# Account details

`$suqo->accountDetails` — one operation: `retrieve`. Signature in
`api-surface.md`. Added in 2.0.0.

The account a request runs as, with the details it was registered with. With
your key alone it is your own account; on a client built with
`SuqoClient::withAccount()` (`client-setup.md`) it is that sub-seller's.

Named `accountDetails`, not `account` — `$suqo->account` already reads the
`usr_…` id a `withAccount()` client is bound to.

## The record

`Suqo\Model\AccountDetails` — the fields of a `SubSeller` (`id`, `email`,
`legalBusinessName`, `kyc`, `createdAt`; see `sub-sellers.md`), plus what was
sent at registration: `phone`, `contactPersonName`, `businessAddress`,
`taxDocumentType`, `number`, `businessLogo` (a URL, or `null`) and
`registrationDocument` (`?KycDocumentLink`: `url`, `contentType`,
`fileName`). All `?string` unless noted, plus `toArray()`.

`registrationDocument->url` is a signed link that expires, so fetch the
account again rather than storing it. `kyc` reads as on `subSellers->list()`,
including `rejectionReason` while the KYC is rejected.

## Reading it

```php
$account = $suqo->withAccount('usr_8c1d2e3f4')->accountDetails->retrieve();

echo $account->legalBusinessName, ' — ', $account->kyc?->status, PHP_EOL;

if ($account->kyc?->rejectionReason !== null) {
    echo 'rejected: ', $account->kyc->rejectionReason, PHP_EOL;
}
```

`GET /api/v1/account/`. Works whatever the KYC status, so it never throws
`KycRequiredError` — a rejected sub-seller can read why. Throws
`PermissionDeniedError` (403) when the `Suqo-Account` id names an account you
don't act for. A `GET`, so it is retried like any other.

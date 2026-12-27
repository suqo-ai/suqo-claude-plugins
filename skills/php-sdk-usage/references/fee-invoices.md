# Fee invoices

`$suqo->feeInvoices` — two operations: `list`, `autoPaging`. Signatures in
`api-surface.md`. Added in 2.0.0.

The fee invoices you issued to your sub-sellers, plus SUQO's own invoices on
your links. Only the key's own account reads them, and it needs a verified
KYC (`KycRequiredError` otherwise). Every call throws `SuqoConfigError`,
before any request, on a client built with `SuqoClient::withAccount()`.

The `invoice.issued`, `invoice.paid` and `invoice.reminder` webhook events
(`webhooks.md`) tell you when these change.

## The record

`Suqo\Model\FeeInvoice`, every property `?string` unless noted, plus
`toArray()`:

| Property | Notes |
| --- | --- |
| `number` | The invoice number. |
| `issuer` | The `usr_…` id of the account that issued it, or the literal `suqo`. |
| `payer` | The `usr_…` id of the account that pays it. |
| `period` | `Y-m-d`. |
| `mode` | `live` or `test`. |
| `amount` / `paidAmount` | Decimal strings, three places. |
| `paidAt` | Set once paid. |
| `status` | `open` or `paid`. |

The strings stay strings, so a value added server-side needs no SDK release.

## Listing

```php
$page = $suqo->feeInvoices->list(pageSize: 50);

foreach ($page->results as $invoice) {
    echo $invoice->number, ' ', $invoice->status, ' ', $invoice->amount, PHP_EOL;
}
```

`GET /api/v1/fee-invoices/` — one page, newest period first. Same
`page`/`pageSize`/`cancellation` parameters as every other paginated
resource (`products.md`).

## Every page, lazily

```php
foreach ($suqo->feeInvoices->autoPaging() as $invoice) {
    if ($invoice->status === 'open') {
        echo $invoice->number, ' owes ', $invoice->amount, PHP_EOL;
    }
}
```

Both throw `Suqo\Exception\SuqoError` or a subclass (plus the
`withAccount()` guard, `SuqoConfigError`, before any request); only
`list`/`autoPaging` are retried, being `GET`s.

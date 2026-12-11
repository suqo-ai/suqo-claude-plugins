# Notification settings

`$suqo->notificationSettings` — two operations: `retrieve`, `update`.
Signatures in `api-surface.md`.

Whether buyers of the sub-seller you act for get email and SMS notices from
your integration. There is one pair of switches per (parent, sub-seller),
and both start on. They only exist while you act as a sub-seller, so call
these on a client built with `SuqoClient::withAccount()` — see
`client-setup.md`. Without an account the API answers 400
(`ValidationError`). The sub-seller's own switch is on its own dashboard, not
here.

## The record

`Suqo\Model\NotificationSettings` — `buyerEmailNotificationsEnabled`,
`buyerSmsNotificationsEnabled` (`?bool`), plus `toArray()`.

## Reading the settings

```php
$shop = $suqo->withAccount('usr_8c1d2e3f4');
$settings = $shop->notificationSettings->retrieve();

echo $settings->buyerEmailNotificationsEnabled ? 'on' : 'off', PHP_EOL;
```

`GET /api/v1/configurations/notifications/`. The first read creates the
pair, both on, so it never answers 404.

## Changing a switch

```php
use Suqo\Params\UpdateNotificationSettingsParams;

$shop = $suqo->withAccount('usr_8c1d2e3f4');

$shop->notificationSettings->update(new UpdateNotificationSettingsParams(
    buyerSmsNotificationsEnabled: false,
));
```

`PATCH /api/v1/configurations/notifications/`. Only the switches you set are
sent — `new UpdateNotificationSettingsParams(buyerSmsNotificationsEnabled: false)`
leaves email notifications exactly as they are. Returns the settings after
the change.

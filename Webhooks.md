## Subscribe to Webhook

```php
$result = Twitch::subscribeWebhook(
    'https://example.com/webhook',           // Webhook Target
    Twitch::webhookStreamMonitor(46327727),  // Topic to Watch
    30,                                      // optional - Lease seconds
    't7453h8tzfvoer'                         // optional - Secret
);
```

## Unsubscribe from Webhook

```php
$result = Twitch::unsubscribeWebhook(
    'https://example.com/webhook',           // Webhook Target
    Twitch::webhookStreamMonitor(46327727)   // Topic to Watch
);
```

## Generate Topic URLs

```php
$topic = Twitch::webhookStreamMonitor(int $user);
$topic = Twitch::webhookTopicUserFollows(int $from);
$topic = Twitch::webhookTopicUserGainsFollower(int $to);
$topic = Twitch::webhookTopicUserFollowsUser(int $from, int $to);
```

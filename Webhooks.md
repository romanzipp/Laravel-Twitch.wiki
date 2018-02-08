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
$topic = Twitch::webhookTopicStreamMonitor(int $user);
$topic = Twitch::webhookTopicUserFollows(int $from);
$topic = Twitch::webhookTopicUserGainsFollower(int $to);
$topic = Twitch::webhookTopicUserFollowsUser(int $from, int $to);
```

# Twitch Webhook Flow

Offical Guide: [https://dev.twitch.tv/docs/api/webhooks-guide](https://dev.twitch.tv/docs/api/webhooks-guide)

### 1. `POST` Client > Twitch

With this request, you tell Twitch to subscribe your client to a specific Webhook.

### 2. `GET` Twitch > Client 

Response GET Payload

```
hub.challenge        z54bvZt345guvGnJhReRTrioJZvft
hub.lease_seconds    0
hub.mode             subscribe
hub.topic            https://api.twitch.tv/helix/streams?user_id=46327727
```

### 3. Respond with `200` & given Challenge

You need to response to the previous GET request with `HTTP/1.1 200 OK` and the give `hub.challenge` as body payload.

### 4. Receive your POST Webhooks

Twitch will now send you the default Webhook Events via POST request.
# Reference

See [the reference wiki](/romanzipp/Laravel-Twitch/wiki/Full-reference) für all endpoints.

# Pagination

```php
Route::get('/', function (\romanzipp\Twitch\Twitch $twitch) {

    // Fetch first set of followers
    $followsResult = $twitch->getFollowsTo(48865821);

    // Fetch next set of followers
    $nextFollowsResult = $twitch->getFollowsTo(48865821, $followsResult->next());

    // Fetch previous set of followers
    $nextFollowsResult = $twitch->getFollowsTo(48865821, $followsResult->back());
});
```

# Insert user objects

The new API does not include the user objects in endpoints like followers.

```json
[
  {
    "from_id": "123456",
    "to_id": "654321",
    "followed_at": "2018-01-01 12:00:00"
  }
]
```

You can just call the `insertUsers` method to insert all users.

```php
$result = $twitch->getFollowsTo($userId);
$result->insertUsers('from_id'); // Insert users identified by "from_id"
```

**New Result data:**

```json
[
  {
    "from_id": "123456",
    "to_id": "654321",
    "followed_at": "2018-01-01 12:00:00",
    "user": {
      "id": "123456",
      "display_name": "HerrAusragend",
      "login": "herrausragend"
    }
  }
]
```
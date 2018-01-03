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
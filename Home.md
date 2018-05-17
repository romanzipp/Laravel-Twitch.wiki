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

# Examples

## Get Bits Leaderboard with Users

```php
public function index(Request $request, Twitch $twitch)
{
    $twitch->setToken(/* user token */);

    // Get Bits data. We only receive a "user_id"

    $bits = $twitch->getBitsLeaderboard()->data;

    // Convert Bits data to an array of User Ids

    $userIds = collect($bits)->map(function ($bit) {
        return $bit->user_id;
    })->toArray();

    // Fetch the Users data

    $users = collect($twitch->getUsersByIds($userIds)->data);

    // Map the user to the Bits object

    $bitsWithUsers = collect($bits)->map(function ($bit) use ($users) {

        $bit->user = $users->where('id', $bit->user_id)->first();
        return $bit;
    });

    return view('bits-leaderboard', compact('bitsWithUsers'));
}
```
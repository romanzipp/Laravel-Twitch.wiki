## Users

`getAuthedUser(string $token = null)`

`getUsers(array $parameters)`

`getUserById(int $id, array $parameters = [])`

`getUserByName(int $name, array $parameters = [])`

`getUsersByIds(array $ids, array $parameters = [])`

`getUsersByNames(array $names, array $parameters = [])`

`updateUser(string $description)`

## Games

`getGames(array $parameters)`

`getGameById(int $id)`

`getGameByName(string $name)`

`getGamesByIds(array $ids)`

## Streams

`getStreams(array $parameters = [], Paginator $paginator = null)`

`getStreamsByUserId(int $id, array $parameters = [], Paginator $paginator = null)`

`getStreamsByUserName(string $name, array $parameters = [], Paginator $paginator = null)`

`getStreamsByUserIds(array $ids, array $parameters = [], Paginator $paginator = null)`

`getStreamsByUserNames(array $names, array $parameters = [], Paginator $paginator = null)`

`getStreamsByCommunity(int $id, array $parameters = [], Paginator $paginator = null)`

`getStreamsByCommunities(int $ids, array $parameters = [], Paginator $paginator = null)`

`getStreamsByGame(int $id, array $parameters = [], Paginator $paginator = null)`

`getStreamsByGames(int $ids, array $parameters = [], Paginator $paginator = null)`

## Streams Metadata

`getStreams(array $parameters = [], Paginator $paginator = null)`

## Follows

`getFollows(int $from = null, int $to = null, Paginator $paginator = null)`

`getFollowsFrom(int $from, Paginator $paginator = null)`

`getFollowsTo(int $to, Paginator $paginator = null)`

## Clips

`createClip(int $broadcaster)`

`getClip(string $id)`

`createEntitlementUrl(string $manifest, string $type = 'bulk_drops_grant')`
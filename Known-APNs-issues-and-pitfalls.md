This is a temporary page, which aims to describe some known and shared problems one could encounter while sending requests to APNs.

## Reusing connection with different JWT and topic, makes the request fail

Apparently, on APNs side there's a token-authentication caching mechanism for which a connection is associated with a team identifier (in the JWT) or `key` / `keyId`. For this reason, sending multiple notifications against multiple `teamIdentifiers` / `key` through the same connection, will make some requests to fail with a `403 InvalidProviderToken`. This is valid as well if the request that opened the connection fails.

It is not exactly known what is the amount of time for which each connection remains associated with the same `teamIdentifier`, but "sharding" the connection is a good thing.

What about `hapns`? `hapns` is immune to this mechanism. In fact, in order to send a notification, you need to have to use a connector for each request. Each connector is associated with a set of `keyId`, `key` and `teamIdentifier` and owns the pool of connections and the JWT token for that connection.

More details can be found here: https://stackoverflow.com/questions/42549421/ios-sending-push-with-apns-auth-key-suddenly-403-forbidden-reasoninvalid
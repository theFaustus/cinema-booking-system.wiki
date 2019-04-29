## Android Authentication

Authentication on the android client follows the same behaviour as between the server and angular client, token based authentication. See more about the [server authentication ](https://github.com/theFaustus/cinema-booking-system/wiki/Security).

Android application retrieves the token from server and stores it in its shared preferences for later use. While checking the source code with Retrofit with you may notice a service generator, which creates a Retrofit service for querying the server via its REST endpoints, but to query the server you need to be authenticated so OkHttp3 interceptors are used to add the requested headers on every request using the retrieved token from shared preferences.


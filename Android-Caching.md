## Android Caching

Caching was implemented on the OkHttp3 level via its cache mechanism.
The OkHttp3 caches HTTP and HTTPS responses to the filesystem so they may be reused, saving time and bandwidth. So whenever a request is made, the interceptors added to the retrofit services will query the cache dir.

### Caching Policy

1. Usually, when the device is offline, we get an UnknownHostException and no data is retrieved. Caching allows us to access the response that was last fetched and show it to the user while the device is offline.

2. When an identical request is made within a given time frame. There are cases when a device sends multiple identical API requests to the server in a short time period. Usually, in such cases, the data does not change - wasting time and resources to get identical data from the server. Hence, we can use cache to fetch the same response that was received in the first call. It is important to consider the time period under which the cached response is to be returned instead of making a new API request.

![](https://cdn-images-1.medium.com/max/1400/1*X8clb2gjCfTtlf2B7HU6Tw.png)
## Android Interface Specs

Android client interacts with the following endpoints in order to satisfy its features.

### Mapping on server
| Endpoint identifier |	Method |	Method |	Message Details |
|-------|-----|-----|-----|
|  `@PostMapping(value = "/v1/api/validation")`     | POST | allowAttenderIn |  n/a |
|  `@GetMapping(value = "/v1/api/attend-attempt-history/{encryptedOrderId}")`     | GET | getAttendAttemptHistory |  n/a |
|  `@PostMapping(value = "/v1/api/auth/sign-in")`     | POST | authenticateUser |   n/a  |   
 
### Retrofit mapping on android client

| Endpoint identifier |	Method |	Method |	Message Details |
|-------|-----|-----|-----|
|  `@POST("validation")`     | POST | validate |  n/a |
|  `@GET("attend-attempt-history/{encryptedOrderId}")`     | GET | getAttendAttemptHistoryFor |  n/a |
|  `@POST("auth/sign-in")`     | POST | login |  n/a |
 

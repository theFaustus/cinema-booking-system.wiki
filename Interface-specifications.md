## Interface specifications

| Endpoint identifier |	Method |	Method |	Message Details |
|-------|-----|-----|-----|
|  `@PostMapping(value = "/v1/api/auth/sign-in")`     | POST | authenticateUser |   n/a  |   
|  `@PostMapping(value = "/v1/api/auth/sign-up")`     | POST | registerUser |   n/a  |   
|  `@GetMapping(value = "/v1/api/halls")`     | GET | getAllHals |   n/a  |   
|  `@PostMapping(value = "/v1/api/halls")`     | POST | addHall |   n/a  |   
|  `@GetMapping(value = "/v1/api/halls/{hallId}/")`     | GET | getHallById |   n/a  |   
|  `@DeleteMapping(value = "/v1/api/halls/{hallId}/")`     | DELETE | deleteHallById |   n/a  |   
|  `@GetMapping(value = "/v1/api/halls/{hallId}/seats")`     | GET | getSeatsByHallId |   n/a  |   
|  `@PostMapping(value = "/v1/api/movie-sessions")`     | POST | addMovieSession |   n/a  |   
|  `@GetMapping(value = "/v1/api/movie-sessions/{movieSessionId}/")`     | GET | getMovieSessionById |   n/a  |   
|  `@DeleteMapping(value = "/v1/api/movie-sessions/{movieSessionId}/")`     | DELETE | deleteMovieSessionById |   n/a  |   
|  `@PostMapping(value = "/v1/api/movie-sessions/{movieSessionId}/booked-movies")`     | POST | bookMovie |   n/a  |   
|  `@GetMapping(value = "/v1/api/movies")`     | GET | getAllMovies |   n/a  |  
|  `@PostMapping(value = "/v1/api/movies")`     | POST | addMovie |   n/a  |    
|  `@GetMapping(value = "/v1/api/movies/{movieId}/")`     | GET | getMovieById |   n/a  |
|  `@GetMapping(value = "/v1/api/movies/{movieId}/sessions")`     | GET | getAllMovieSessionsByMovieId |  n/a |
|  `@DeleteMapping(value = "/v1/api/movies/{movieId}/sessions")`     | DELETE | deleteAllMovieSessionsByMovieId |  n/a |
|  `@GetMapping(value = "/v1/api/users")`     | GET | getAllUsers |  n/a |
|  `@PutMapping(value = "/v1/api/users/{userId}/")`     | PUT | updateUser |  n/a |
|  `@DeleteMapping(value = "/v1/api/users/{userId}/")`     | DELETE | deleteUser |  n/a |
|  `@GetMapping(value = "/v1/api/users/{userId}/booked-tickets")`     | GET | getBookedTickets |  n/a |
|  `@PostMapping(value = "/v1/api/users/{userId}/disable")`     | POST | disableUser |  n/a |
|  `@PostMapping(value = "/v1/api/users/{userId}/enable")`     | POST | enableUser |  n/a |
|  `@GetMapping(value = "/v1/api/users/{username}/")`     | GET | getByUsername |  n/a |
|  `@PostMapping(value = "/v1/api/validation")`     | POST | allowAttenderIn |  n/a |
|  `@GetMapping(value = "/v1/api/attend-attempt-history/{encryptedOrderId}")`     | GET | getAttendAttemptHistory |  n/a |


 

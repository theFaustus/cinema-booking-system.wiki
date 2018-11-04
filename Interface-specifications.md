## Interface specifications

| Endpoint identifier |	Method |	Description |	Message Details |
|-------|-----|-----|-----|
|  `@PostMapping(value = "/rest/v1/login")`     | POST | Logs in a user |   n/a  |   
|  `@PostMapping(value = "/rest/v1/register")`     | POST | Registers in a user |   n/a  |   
|  `@GetMapping(value = "/rest/v1/attendAttemptHistory/{encryptedOrderId}", produces = "application/json")`     | GET | Returns the attend attempt history |   n/a  |   
|  `@PostMapping(value = "rest/v1/validate", produces = "application/json")`     | POST | Validates a ticket |   n/a  |   
|  `@PostMapping(value = "/rest/v1/bookSeat")`     | POST | Books a seat for a movie |   n/a  |   
|  `@GetMapping(value = "/rest/v1/adminProfile")`     | GET | Obtains the administrator profile |   n/a  |   
|  `@GetMapping(value = "rest/v1/userProfile")`     | GET | Obtains the user profile |   n/a  |   
|  `@PostMapping(value = "/rest/v1/disableUser")`     | POST | Block an user |   n/a  |   
|  `@PostMapping(value = "/rest/v1/enableUser")`     | POST | Enables an user |   n/a  |   
|  `@GetMapping(value = "rest/v1/search")`     | GET | Get movies based on criterias |   n/a  |   



 

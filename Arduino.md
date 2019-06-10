## Arduino
### Description

A basic stop light (red/yellow/green) that is controlled by * a remote Jenkins installation via a REST API in order to 
reflect a built job status. The board runs a basic HTTP Server, that allows to control a 3 color 24V StackLight. The stacklight is connected via a relay module and it is controlled via simple digital outputs. The board also has a infrared obstacle detection sensor (with digital output) that is used as a reset button. Ethernet uses DHCP. At startup it will output the assigned IP into the serial monitor. Check the [scheme](https://github.com/theFaustus/cinema-booking-system/wiki/Arduino-Scheme).

### REST API:
| Request | URI                    | Reply                       | Result
|-------|-----|-----|-----|  
| GET     | `HTTP://board_IP/stop/`  | HTTP 200 OK                 | Turn stoplight OFF 
| GET     | `HTTP://board_IP/start/` | HTTP 200 OK                 | Turn only YELLOW color on 
| GET     | `HTTP://board_IP/ok/`    | HTTP 200 OK                 | Turn only GREEN color on 
| GET     | `HTTP://board_IP/nok/`   | HTTP 200 OK                 | Turn only RED color on 
| GET     | `HTTP://board_IP/xmas/`  | HTTP 200 OK                 | Turn all 3 colors on in a pattern
| GET     | `HTTP://board_IP/all/`   | HTTP 200 OK                 | Turn all 3 colors on 
| GET     | `HTTP://board_IP/warn/`  | HTTP 200 OK                 | Alert yellow color for deploy
| ANY     | `any`                    | HTTP 405 Method Not Allowed | Any other call is not allowed, board won't do anything

### Jenkins interaction:

Basically Jenkins does the following calls regarding the stage:
* stage('Build') - `HTTP://board_IP/start/`
* stage('Deploy') - `HTTP://board_IP/warn/`

And the following calls regarding the post declarative actions:

* post - always - `HTTP://board_IP/xmas/`
* post - success - `HTTP://board_IP/ok/` 
* post - failure - `HTTP://board_IP/nok/`

### To use with Jenkins:
* If you are deploying in local area network, then change the ip in Jenkins pipeline to the corresponding one.
* If you are deploying in cloud, then you`re going to need NGROK to expose the your local ip and use the ngrok public domain in the Jenkins pipeline.


## Android Client
### Description

CBS - Ticket Validator is a ticket validation module for Cinema Booking System (CBS) product suite. The app allows you to scan and validate ticket barcodes using phone’s camera. CBS is modern and web based ticketing software for cinemas. 

For more information about CBS ticketing solution, please visit [CBS page](https://github.com/theFaustus/cinema-booking-system/wiki) .

NOTE: Running CBS system is required for a proper functioning of the android app.
### Details

* The android application communicates with the server (CBS) through a [REST interface](https://github.com/theFaustus/cinema-booking-system/wiki/Android-Interface-Specs).
* [Authentication](https://github.com/theFaustus/cinema-booking-system/wiki/Android-Authentication) is implemented via OkHttp3 interceptors.
* [Caching](https://github.com/theFaustus/cinema-booking-system/wiki/Android-Caching) is also implemented on the OkHttp3 level when building the Retrofit services.
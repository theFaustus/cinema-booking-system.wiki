## Android Client
### Description

CBS - Ticket Validator is a ticket validation module for Cinema Booking System (CBS) product suite. The app allows you to scan and validate ticket barcodes using phone’s camera. CBS is modern and web based ticketing software for cinemas. 

For more information about CBS ticketing solution, please visit [CBS page](https://github.com/theFaustus/cinema-booking-system/wiki) .

NOTE: Running CBS system is required for a proper functioning of the android app.
### Details

* The android application communicates with the server (CBS) through a [REST interface](https://github.com/theFaustus/cinema-booking-system/wiki/Android-Interface-Specs).
* [Authentication](https://github.com/theFaustus/cinema-booking-system/wiki/Android-Authentication) is implemented via OkHttp3 interceptors.
* [Caching](https://github.com/theFaustus/cinema-booking-system/wiki/Android-Caching) is also implemented on the OkHttp3 level when building the Retrofit services.

### Features
The application is implemented as simple as possible to be handy and useful for operators at cinemas. Mainly it supports 2 features :
* Scanning a ticket - The process of scanning the ticket requires the client to book a seat and retrieve the ticket in his email. Then the client has basically 2 options, to print the ticket or come with the electronic variant. The operator will scan the QR Code which will provide a verdict : is the customer allowed to enter or not. Also after scanning is possible to view the entry attempts history.
* View entry attempts - In some cases operator may want to view the history of scans of a ticket. This is possible in 2 ways, with scanning the QR Code or manually entering the encrypted order id which comes on the pdf.
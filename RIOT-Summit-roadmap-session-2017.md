Agenda
------
1. Agenda Bashing
2. Documentation/Web page
3. Power management
4. Network stack - lower layers
5. Network stack - upper layers
6. Software update
7. Security
8. Build System
9. Testing
10. AOB

Meeting Details
---------------
### Attendees
* Emmanuel Baccelli
* Ludwig Knüpfer
* Kaspar Schleiser
* Vincent Dupont
* Koen Zandberg
* Cédric Adjih
* Alexandre Abadie
* Robert Hartung
* Kai Beckmann
* Matthias Miehl
* Francisco Javier Acosta Padilla
* Gaetan Harter
* Kai Beckmann
* Frederic Saint-Marcel
* Michel Rottleuthner
* Jose Ignacio Alamos
* Paul Vollebregt
* Oleg Hahm

### Protocol
* Oleg

## Agenda Bashing

Build system was added to the agenda

## Documentation/Web page

Agreement made to put a more prominent link to the virtual machine setup (vagrant) for RIOT development machine on the RIOT web page.
Also, the link to the RIOT tutorial should be very prominent on the RIOT web page.
This will be part of the (hopefully soon) coming web page revamp.

It was proposed to reduce the points of entry (web page, wiki, API documentation).

Following the advices made in the talk by Eric, it should be documented which QA and security measures (e.g., CI tests, static code analysis, security mailing list) are taken.

It was (once again) discussed how to semi-automatically document the maturity/stability and feature-completeness of for supported boards.
The questions regarding the level of details, whether the page should be editable manually, and if it can be derived from doxygen documentation remained open.
Agreement made to take the discussion to the mailing list (@kaspar030).

## Power management

The current concept is broken.
Two revisions of a new concept were made by Robert.
UART is identified as one problem, because it is used in diverging contexts.
The issue of timers is a topic on its own.
It was proposed to integrate a timer GPIO timer selection into the periph API.

## Network stack - lower layers

Work ongoing for:
 * BLE
 * Lora
 * TSCH

## Network stack - upper layers
##  Software update
## Security
## Build System
## Testing
## AOB
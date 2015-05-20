### Goals

* implement handling of error packets with error code 4 (illegal TFTP operation) on client & server
* implement handling of error packets with error code 5 (unknown transfer ID) on client & server
* extend error simulator to modify packets such that error packets with code 4, 5 are triggered
    * includes functions to modify each section of each type of packet 

### Timing Diagrams

1. Error code 4 - client to server - corrupted request packet
2. Error code 4 - server to client - corrupted request packet
3. Error code 4 - client to server - corrupted data/ack packet
4. Error code 4 - server to client - corrupted data/ack packet
5. Error code 5 - client to server - data/ack/error packet with bad TID
6. Error code 5 - server to client - data/ack/error packet with bad TID
7. (possibly more if other scenarios are identified)

### Tentative task breakdown

* ErrorSimulator (including UI) - Mamoon & Logan
* Client (including Receiver) - Yubin, Jason
* Server (including Sender) - Taqi, Nigel
* All members will draw a timing diagram, one person shall recreate them with diagram software (e.g. draw.io)

### Other notes

* A new Parser class is to be created which will encapsulate parsing of any type of packet, and throw appropriate exception if error is found
    * (I will do this tonight or tomorrow so it can be used everywhere - Nigel)

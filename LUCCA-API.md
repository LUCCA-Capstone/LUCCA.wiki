This document serves as a technical reference for the LUCCA API provided for the sponsor's station hardware.

It will include use cases and complete expected exchanges between the API endpoint and a station.

### 1. **Terminology**

The term “system” refers to the sum total of all components involved in the operation of the product to which this document is related, and all stored data and runtime state that controls the behavior of those components.

The term “station” indicates a hardware component in the system, to be designed and built by the project sponsors, which will be the physical human interface through which a system user will request access to use a lab resource. The station is assumed to have the capability to prevent a user from using a lab resource if instructed that they are not authorized for access.

“System controller” refers to the central software which coordinates the system’s stations, and to the hardware platform on which it runs. The system controller is assumed to be a server-style software service, which communicates over the network with the system’s stations and any other distributed components of the system, using HTTPS.

### 2. **Assumptions**

Following is a list of conditions on which the LUCCA API (and the associated functionality of the system) depends. Should any of these conditions fail to be met, the system may fail or exhibit undefined behavior. Ensuring that these conditions are met is determined to be outside of the scope of this project, falling instead on the project sponsor, or any future system administrators using the system, for reasons of practicality.

The station is expected to have knowledge of the following information:

- **2.1.** The network information necessary to function as an independent TCP/IP node (e.g. its own IP address, netmask, and default gateway)

- **2.2.** The network identity of the system controller, such that the station can send data to the system controller unaided (e.g. the IP address of the controller)

- **2.3.** A token that uniquely identifies it among the system’s stations (e.g. a UUID or unique serial number)

- **2.4.** A current certificate signed by an authority that the system controller recognizes as valid, which can be used to construct a TLS socket.

- **2.5.** Its own current enablement state (e.g. enabled and allowing use of the associated lab resources, or disabled and denying use of those resources)

- **2.6.** A text string which can be used to identify the user who authorized the station (e.g. the id associated with the user account used to authorize the station) [only when the station is enabled]

- **2.7.** Such short-term state data as is necessary to complete a TLS handshake with the controller, and then maintain this secure connection for the duration of a brief exchange

Any other information not listed here is either unnecessary, or is maintained and used elsewhere in the system.

The station and the system controller shall be connected to a contiguous network in such a way that either one can transmit data to the other in an asynchronous manner, and receive an appropriate response in a reasonable time frame. For the purposes of this document, “reasonable” shall mean that any delays imposed by transit across the network itself shall not exceed 1 second for a round-trip exchange initiated from either component (station or controller). In common terms, this means an average network latency of 0.5 seconds or less between the two nodes. Additional delays imposed by computation done on the system controller are not covered under this assumption.


### 3. **Use cases**

Use cases for this API include, but are not limited to, the following:

- **3.1.** A lab user wishing to be granted access to a lab tool or other station-controlled resource submits an identification token to a disabled station through any method that the station accepts (e.g. the user swipes an RFID badge at an RFID-enabled station).
The station initiates an exchange with the system controller, and informs the controller that a user has requested to enable the station. If the controller deems that the user is permitted to use the resource, it sends an instruction to the station to switch to an enabled state, and includes a string identifying the user responsible for enabling it.

- **3.2.** A user gains permission to use a lab resource from a lab manager. The user’s account credentials show no authorization according to the system controller.
The user requests access to the station, and the controller denies access.
Within 10 seconds, a lab manager submits their own credentials at the same station. The system controller detects the temporal proximity of the two access requests and the elevated authority of the second request, and interprets this as an authorization change. The system controller updates the stored permissions information for the first user, and instructs the station to switch to enabled mode, with the first user as the responsible party.

- **3.3.** A user requests access to a station, while the station is already enabled under a different user’s permissions. The system controller ignores the access request, the station stays enabled, and the associated user does not change.

- **3.4.** A user submits their ID information at an enabled station to which they are already associated. The system controller interprets this as a request to end that user’s usage of the station, and sends an instruction to the station to switch to a disabled state

### 4. **API features**

The API supports HTTPS/1.1 with JSON payloads over TLS 1.1 or greater, and five API actions, which are enumerated in **4.2.** through **4.5.** below.

All of the listed actions expect that the request includes a non-standard message header, ‘Station-ID’, whose value shall be the ID string of the transmitting station. This ID string shall be an ASCII-encoded alphanumeric string of not more than 48 characters.

Except as noted below, the nominal HTTP response codes returned by the API are as follows:

* 200 OK - this indicates that the action was accepted and processed in an appropriate manner.  
* 400 Bad Request - this indicates that the action was malformed in some way, such as a missing required header, or an unrecognized route.  
* 401 Unauthorized - see section 4.1. for notes on station authentication.
* 403 Forbidden - see section 4.1. for notes on station authentication.

- **4.1. API authentication**

All actions submitted to the system controller via the API must be authenticated. The nominal authentication strategy assumed by the controller is TLS 1.1 or greater with certificate-based client authentication. As noted in 2.4. This assumes that each station has a valid, signed PKI certificate that identifies the station.

Any action submitted without proper authentication will be discarded without processing. The system controller will respond with a response code of ‘401 Not Authorized’ in the case of a client that has failed to establish its identity with a valid certificate.

Any action which is submitted by a client which presents a valid, signed certificate together with an unrecognized ID string in the ‘Station-ID’ field shall likewise be discarded without processing (*except* as noted in 4.5.) and in any case will receive a response code of ‘403 Forbidden’.

- **4.2. User access request**

User access requests are HTTP requests of the following form:
    
`POST /api/user-access`

This action is provided for the station to communicate to the system controller that a user has submitted an access request.

The request is expected to include the following non-standard header field:

    Station-State: <station state>

This header indicates the current state of the station (as it was before the badge swipe was made). The value <station state> **must** be either “Enabled” or “Disabled”, which indicates the state that the controller wishes the station to be in after the request was processed.

The body of this request must include a user identity token as the request body, which will identify the account of the user requesting access to the station’s resources. This user identity token is interpreted as a UTF-8 string, though the encoding transmitted by the sender is likely not important as long as it is consistent across the implementation. It is truncated at 200 characters.

If a correctly-formed user access request is received by the API and the user is permitted to use the station, the API will respond with ‘200 OK’ in the reply body, its own ‘Station-State’ header.
In the response, the ‘Station-State’ header indicates the state that the station should be in after the badge request is processed. If the response ‘Station-State’ value matches the value in the request ‘Station-State’, this indicates that no state change should occur.

If <station state> is “Enabled”, the following header fields will also be included in the response:

    User-ID-String: <user ID>

where <user ID> will be a UTF-8 encoded human-friendly string of 60 or less characters, associated with the user identity token which the controller believes to be responsible for enabling the station.

If a correctly-formed user access request is received by the API, but the identified user is *not* permitted to use the station, the API will respond with ‘403 Forbidden’, and no “User-ID-String:” header.
The station must not take this as an instruction to change its enablement state. This response may be handled in any other way, or silently discarded without any action.

Any other violations of the header field requirements described here (except as described in section **4.1.**) will result in the API returning a reply status code of “400 Bad Request” with no further response body.

- **4.3. Local reset notification**

Hardware reset notifications are of the following form:

`POST /api/local-reset`

The hardware reset notification is an informational action provided as a method for a station to indicate that a hardware reset button or similar unauthenticated local mechanism was used to disable the station and end the most recent active user’s station enablement.

In no case should the API respond with a request body other than the status code.

- **4.4. State recovery request**

State recovery requests are of the following form:

`GET /api/last-state`

This API feature is provided as a method for stations to ask the system controller what state they are expected to be in. The intended use case is scenarios where the station has been power-cycled, or has been unable to establish a heartbeat for extended periods of time.

Should the server respond with “200 OK”, the response will also include one or both of the following header fields, exactly as defined in section 4.2.
The contents of these fields will be just as they were in the last “200 OK” API response to a user access request from this station.

```
Station-State: <station state>
User-ID-String: <user ID>
```

If no remembered state exists for the station on the system controller (e.g. if both the station and the controller were power-cycled), the default response header field value will be:

`Station-State: Disabled`

As with user access request responses, the “User-ID-String:” field is omitted when <station state> is “Disabled”.

A note: Stations may optionally be implemented in such a way as to issue periodic “last-state” actions simply to log or control for desynchronization between the controller and the station.

- **4.5. Heartbeat echo**

Heartbeat echoes are of the following form:

`POST /api/station-heartbeat`

This feature is provided to allow the API to respond to a heartbeat packet from the station. It requires the station authentication strategy and associated request header fields defined in section **4.1.** See **4.5.1.** for special notes on station controller behavior with “403 Forbidden” responses for this action.

When the API responds with “200 OK” it will additionally include a response header field bearing a datestamp. This shall be suitable for the station to use to update an internal clock if needed.

The API will respond to heartbeat echo requests as frequently as every 2 seconds, and will provide a current datestamp with each one, allowing a clock-bearing station to minimize clock drift without needing to implement complex protocols such as NTP, by issuing heartbeat echoes at need.

The timestamp field will be of the form:

`Date: <datestamp>`

where <datestamp> is a datestamp in the “IMF-fixdate” format as defined in RFC 7231. These datestamps look like this:

`Tue, 15 Nov 1994 08:12:31 GMT`

Note that due to a lack of control for network latency and other factors, the accuracy of this datestamp is not high. If used frequently it should be sufficient to keep error within a few seconds. It is likely to be useful for humans, and much less so for machines. Software running on the station that depends on an accurate system clock, such as certain encryption and authentication protocols, may fail intermittently or altogether if relying on this mechanism for accurate timekeeping.

- **4.5.1. Controller handling of unrecognized heartbeats**

In the particular case of the ‘station-heartbeat’ heartbeat API action, the station controller processes actions from unrecognized station IDs even though it still returns a “403 Forbidden” response code.

Whenever the controller receives a heartbeat from an unrecognized station, the Station-ID, network identity, certificate information, and the current timestamp are all recorded in a database. At a later time, any system administrator can review the list of stored, unrecognized station IDs as a list of “unassociated stations”.

Through the administrator interface, the system administrator can permanently register the station with the system controller, thereby adding its station ID to the list of associated nodes.

Because of this behavior, receiving a “403 Forbidden” response from the cotrollel initially upon deploying a station should not be handled as a sign of unexpected behavior in the system. After an administrator associates the station with the system, further heartbeats should result in a “200 OK” response. At this point, continued receipt of a 403 response can be considered an error, but handling of this scenario is likely to fall into the human domain.

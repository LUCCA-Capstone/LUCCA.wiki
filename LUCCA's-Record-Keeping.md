The LUCCA software keeps track of many different types of interactions between itself, the user, and the hardware.  Below you will find the default _Event Types_, _Entity Fields_, and example use cases for the different types of logging provided by the LUCCA's software.

| Event Type | Entity | Example |
| ---------- | ------ | ------- |
| user traffic | user badge id | clock-in and clock-out of the lab, using and logging out of stations, rejected badge swiped, etc. |
|privileges | modified user | Adding and removing station permissions to a user account, promoting or demoting managers, promotion to admin |
|administration | admin responsible | Admin GUI activity: check out a user, alter account data, etc |
| station | station ID | heartbeat from unrecognized station, heartbeat with invalid SSL cert, station set online or ofline by admin, etc. |
| internal error | error location (function name) | Program logic error that is caught safely can be logged here, i.e. bugs in the code and not normal operational errors. |
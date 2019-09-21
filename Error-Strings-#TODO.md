Please note:
* You can find most Errors in _Sourcemod/logs/KACR.log_
* The Log contains much Stuff, all Errors and Warning are marked with Brackets [] before the Error String.
* An Erros is if an Action got aborted with critical Consequences for Example if an Module dosent work. An Warning is just an Alert that tells you something isent as it supposed to be
* The following Error String are listed along with their Source Module, an Explanation how it came to this, and how to possibly solve the Problem
### KACR
* [Warning] Sourcebans++ and Sourcebans 2.X are installed at the same Time! This can Result in Problems, KACR will only use SB++ for now - Having multiply Sourcebans Version installed at the same Time is bad - Decide either to use SB2.X OR SB++

### Client

### Commands

### Cvars
* [Error] Failed getting first ConVar - KACR tried to Scan the Servers CVars but something went wrong - Open up an Issue on GitHub to get this fixed
* [Warning] ... doesn't have a periodic Timer running and no active Queries - Someone used kacr_cvars_status and this Warning appeaed. KACR normally saves the last Clients Query and the Time, in this Case both dident got saved - Normally this shouldent happen even doe its not critical, if it appears more often you should open up an Issue on GitHub

### Eyetest

### Rcon

### Status

### Stocks

### Network - Not Included in the Current Version
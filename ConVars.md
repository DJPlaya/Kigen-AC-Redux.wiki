Please note:
* A Config File will be created automatically
* If any of this ConVars do not work, the Module propably got disabled, check kacr_status for this
#
ConVar | Possible Value | Description
------------ | ------------- | -------------
kacr_version | Dont | KACR Plugin Version (do not touch)
kacr_client_enable | 1/0 | Enable the Client Protection Module
kacr_client_antirejoin | 1/0 | (CSS/CSGO only) This will prevent people from leaving the game then rejoining to respawn
kacr_client_nameprotect | 1/0 | This will protect the Server from name Crashes and Hacks
kacr_client_antispamconnect | 0-120 | Seconds to prevent Someone from reestablishing a Connection. This will also set the Time for the Action, Value will be Round down to whole Minutes (0 = Disabled)
kacr_net_enable | 1/0 | Enable the Network Module
kacr_cvars_enable | 1/0 | Enable the CVar checking Module
kacr_rcon_crashprevent | 1/0 | Enable RCON Crash Prevention
kacr_eyes_enable | 1/0 | Enable the Eye Test detection Routine
kacr_eyes_antiwall | 1/0 | Enable Anti-Wallhack
kacr_cmds_enable | 1/0 | If the Commands Module of KACR is enabled
kacr_cmds_spam | 0-120 | Amount of Commands in one Second before Kick. 0 to disable
kacr_cmds_log | 1/0 | Log Command Usage. Use only for debugging Purposes
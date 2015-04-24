## How to set custom values for the session ##

As explained [here] (CustomUserTable), just add the ReadUserCommandText at Auth: node in [Config.yaml] (ConfigFile) retriving all data you need in the application.

These additional columns will be available throughout the applications through macros such as %Auth:XXXXX% where XXXXX is the name of custom column added


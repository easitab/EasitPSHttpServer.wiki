# Logger settings

## LogName

Default value: PShttpServer

### Description

Name for logfile. If logname is PShttpServer logfile will be named PShttpServer_todaysdate.log

## LogDirectory

### Default value

logs

### Description

Folder to put logfiles in, relative to where start-httpserver.ps1 is located

## LogLevelSwitch

Default value: INFO

### Description

Default logging level for output with undefined logging level

## writeToHost

Default value: emtpy / blank

### Description

Used when running server in console. Leave empty if not needed, otherwise put in true

## ErrorHandling

Default value: SilentlyContinue

### Description

How to handle errors, more info at https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_preference_variables?view=powershell-5.1#erroractionpreference

## RotationInterval

Default value: 30

### Description

Tells the server for how many days its logs should be saved. When a logfiles CreationTime is less than *RotationInterval* it will be removed.
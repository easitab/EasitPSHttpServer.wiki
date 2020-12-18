
# Table of Contents
1. [Parameters when running script](#Parameters-when-running-script)
2. [Routing](#Routing)
3. [Identifier lookup](#Identifier-lookup)
4. [Logging](#Logging)
5. [EventHandlerExample](#EventHandlerExample)

## Parameters when running script
* BindingUrl = 'http://localhost'
* Port = '9080'
* Basedir = 'resources'
* ErrorHandling = 'SilentlyContinue'

[More info and details](https://github.com/easitab/EasitPSHttpServer/wiki/ServerSettings)

## Routing

### /testfromeasit
Method: POST
#### Response 
* Status code: 200
* HTML-body: Success!

### /fromeasit
Method: POST
#### Response 
* Status code: 200
* HTML-body: Success!
#### Action taken
1. Checks if content type is 'text/xml; charset=UTF-8', if not the server will log 'Invalid content type'.
2. Identifier lookup (More details below). If no match is found the server will log 'No identifier found...'.
3. Convert content of http request from XML to PSObject. Each item will result in a PSObject and each item property will be added to each PSObject as a Property. Each object is added to an array namned 'easitObjects'.
4. Setting "execDir". execDir = "PathToStart-HttpServer.ps1\ValueFromParameterNamedBasedir"
5. Setting "executable". executable = "$execDir\$identifier.ps1"
6. Executing executable with cmdlet Start-Job and passing in the array 'easitObjects' and variable 'execDir'.

### /toeasit
Method: POST
* Status code: 200
* HTML-body: Success!
#### Action taken
1. Checks if content type contains 'application/json', if not the server will log 'Invalid content type'.
2. Converts content of http request from json to PSObject with cmdlet ConvertFrom-Json, result is stored in array 'requestObjects'. 
3. Identifier lookup (More details below). If no match is found the server will log 'No identifier found...'.
4. Setting "execDir". execDir = "PathToStart-HttpServer.ps1\ValueFromParameterNamedBasedir"
5. Setting "executable". executable = "$execDir\$identifierJSON.ps1"
6. Executing executable with cmdlet Start-Job and passing in the array 'requestObjects' and variable 'execDir'.

### /status
Method: GET
#### Response 
* Status code: 200
* HTML-body: Staus: OK!

### /quit
Method: GET
#### Response
* Status code: 200
* HTML-body: Stopping powershell http server... Goodbye!

### /exit
Method: GET
#### Response
* Status code: 200
* HTML-body: Stopping powershell http server... Goodbye!

### Default (if none the above endpoints have been specified)
#### Response 
* Status code: 204
* HTML-body: Unknown endpoint or action!

## Identifier lookup
Depending on what content type is used lookup for identifier is approach diffently. 
### Content type
#### text/xml; charset=UTF-8
In the case of content type xml the following regex 'itemIdentifier">(.*)<\/' is used for lookup. itemIdentifier is an property that you can specify in the export configuration in Easit GO.
If itemIdentifier is not found the following regex is used 'identifier">(.*)<\/'. identifier is an property specified in the item event rule in Easit GO.
All lookups is done against the http request body.
#### application/json
In the case of content type json the following regex '(\?|\&)identifier=(.*)(\&)?' is used against the request URL for lookup.
If identifier is not found in the request URL the same method for lookup as for content type xml is used.

## Logging
Logging is handled by inline function name 'Write-CustomLog'.
Default logging is done at INFO-level to PShttpServer.log in the same folder as start-httpsserver.ps1 is in.
### Params
* Message
* Path = (Join-Path -Path "$($MyInvocation.PSScriptRoot)" -ChildPath "PShttpServer.log")
* Level = 'INFO'
* writeToHost
* ErrorHandling = 'SilentlyContinue'

[More info and details](https://github.com/easitab/EasitPSHttpServer/wiki/LoggerSettings)

## EventHandlerExample
[Information and details](https://github.com/easitab/EasitPSHttpServer/wiki/EventHandlerExample)
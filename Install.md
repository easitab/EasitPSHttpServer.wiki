# Installation & Configuration

## Installation

There are several ways to install and run EasitPSHttpServer but we find it easiest to use for example NSSM (https://nssm.cc/download) to install a Windows service running the server.
*installAsWindowsServer.ps1* can be used to assist you with this.
We do NOT support NSSM in any way and we do NOT expect users take this as a recommendation! It is only an example!

1. Download and extract NSSM to C:\Program Files\
2. Edit the variable *$serviceName* in installAsWindowsServer.ps1 to give the windows service a name of your choice.
3. Open Powershell as administrator, navigate to the folder where *installAsWindowsServer.ps1* and *start-httpserver.ps1* resides.
4. Run installAsWindowsServer.ps1

```powershell
PS C:\> Set-Location "C:\Easit\PSHttpServer\"
PS C:\Easit\PSHttpServer\> installAsWindowsServer.ps1
```

## Configuration

### Default
EasitPSHttpServer looks for *resources*, scripts to run, in a folder named resources that resides in the same folder as *start-httpserver.ps1*.<br>
Logs for EasitPSHttpServer will be written to a folder named *logs* that resides in the same folder as *start-httpserver.ps1*. The file will have a naming format like this *{logFileName}_{today}.log*.<br>
EasitPSHttpServer does not provide any loggning for the script it runs but only for the server itself. However, in the example scripts provided in this "repo" you can some examples to use in your scripts.

### Customization

#### Server settings

serverSettings.xml holds all settings for the server and can be changed to fit your needs. Changes made in this file require a restart of the server to take effect.<br>
An exception to this is for the settings *RequestOutput* and *ResponseOutput*, these can be changed and will take effect without a restart.<br>
[More details here](https://github.com/easitab/EasitPSHttpServer/wiki/ServerSettings)

#### Logger settings

loggerSettings.xml holds all settings for how EasitPSHttpServer handles its logging. Changes made in this file do **NOT** require a restart of the server to take effect.<br>
[More details here](https://github.com/easitab/EasitPSHttpServer/wiki/LoggerSettings)
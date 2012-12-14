The Invoke-EnvironmentCommand cmdlet is used to execute a command on a remote computer as part of deployment. 

If you use this cmdlet to modify the environment instead of PowerShell's built in *Invoke-Command* function, the benefit is that when running a [[Local|Local environment builds]] build, it will run as a local command installing all the components necessary for deployment on your computer.

### Example
````````````````
Invoke-EnvironmentCommand -server "MyServer" -command "$(whoami)"
````````````````

## Invoke-EnvironmentCommand
### Parameters
#### $server
string - The computer to run the command on.
#### $command
string - The command to execute.

## Requirements
The remote computer must have the appropriate PowerShell ports open, have WinRM installed, and permit connection from the build server. It must also have PowerShell 3.0.
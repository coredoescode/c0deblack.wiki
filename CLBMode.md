Module information:
```
Module-Name: CLBMode
Module-Repo: https://github.com/coredoescode/CLBMode
Module-Version: 1.0.2-beta
Module-Author: coredoescode
```

The CLB mode exploit re-enters the OOBE (Out Of Box Experience) to start a command prompt under NT AUTHORITY\SYSTEM at boot. This works by modifying the registry value that points to oobe\windeploy (which is what would normally run upon boot at this stage of system setup) to "cmd.exe /K C:\\blackf8\\dcl.bat" in the event that this was a manual entry to CLB mode, or "cmd.exe /C C:\\blackf8\\taskrun.bat" in the event that this mode was entered to complete a specific task.
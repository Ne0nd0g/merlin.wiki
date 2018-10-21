# Agent Menu
The agent menu context is used to interact with a single agent. The Merlin prompt will include the word `agent` along with the identifier for the selected agent. Type `help` to see a list of available commands for the agent menu context.

```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» help

  COMMAND  |          DESCRIPTION           |            OPTIONS
+----------+--------------------------------+--------------------------------+
  cmd      | Execute a command on the agent | cmd ping -c 3 8.8.8.8
           | (DEPRECIATED)                  |
  back     | Return to the main menu        |
  download | Download a file from the agent | download <remote_file>
  info     | Display all information about  |
           | the agent                      |
  kill     | Instruct the agent to die or   |
           | quit                           |
  main     | Return to the main menu        |
  set      | Set the value for one of the   | maxretry, padding, skew, sleep
           | agent's options                |
  shell    | Execute a command on the agent | cmd ping -c 3 8.8.8.8
  upload   | Upload a file to the agent     | upload <local_file>
           |                                | <remote_file>
```

Available commands:
* [cmd](#cmd)
* [back]()
* [download]()
* [info](#info)
* [kill](#kill)
* [main](#main)
* [set](#set)
* [shell](#shell)
* [upload](#upload)

## cmd
The `cmd` command is used to task the agent to run a command on the host. It is important to note that program must be in the path. This allows you to specify what shell you want to run your command in or if you just want to run the executable. For instance, `ping.exe` is in typically in the %PATH% variable on Windows and works _without_ specifying `cmd.exe`. However, the `ver` command is not an executable in the %PATH% and therefore _must_ be run from `cmd.exe`.

*THIS COMMAND HAS BEEN DEPRECIATED IN FAVOR OF "shell"*

Example using ping:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» cmd  ping 8.8.8.8
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» [-]Created job DTBnkIfnus for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
[+]Results for job DTBnkIfnus

Pinging 8.8.8.8 with 32 bytes of data:
Reply from 8.8.8.8: bytes=32 time=23ms TTL=54
Reply from 8.8.8.8: bytes=32 time=368ms TTL=54
Reply from 8.8.8.8: bytes=32 time=26ms TTL=54
Reply from 8.8.8.8: bytes=32 time=171ms TTL=54

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 23ms, Maximum = 368ms, Average = 147ms
```
Example running `ver` _without_ `cmd.exe:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» cmd ver
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» [-]Created job iOMPERNYGT for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
[+]Results for job iOMPERNYGT
exec: "ver": executable file not found in %PATH%
```

Example running `ver` _with_ `cmd.exe`:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» cmd cmd /c ver
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» [-]Created job IxVXgyIkhS for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
[+]Results for job IxVXgyIkhS

Microsoft Windows [Version 10.0.16299.64]
```

## back
The `back` command is used to leave the Agent menu and return back to the [Main menu](https://github.com/Ne0nd0g/merlin/wiki/Merlin-Server-Main-Menu).

Example:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» back
Merlin»
```

## download
The `download` command is used to download a file from the host where the agent is running back to the Merlin server. The file will be automatically saved in a folder with a name of the agent's identifier in the `data\agents\c1090dbc-f2f7-4d90-a241-86e0c0217786` directory.
Example:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» download C:\Windows\hh.exe
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» [-]Created job NXnhJVRUSP for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
[+]Results for job NXnhJVRUSP
[+]Successfully downloaded file C:\Windows\hh.exe with a size of 17920 bytes from agent to C:\merlin\data\agents\c1090dbc-f2f7-4d90-a241-86e0c0217786\hh.exe
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]»
```

## info
The `info` command is used to get information about a specific agent.
Example:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» info

+---------------------------+-----------------------------------------------+
| ID                        | c1090dbc-f2f7-4d90-a241-86e0c0217786          |
| Platform                  | windows                                       |
| Architecture              | amd64                                         |
| UserName                  | ACME\Dade                                     |
| User GUID                 | S-1-5-21-988272595-2747325887-1861723304-1002 |
| Hostname                  | WIN-7PD32                                     |
| Process ID                | 4120                                          |
| IP                        | [fe80::8893:b524:821:31ba/64                  |
|                           | 169.254.49.186/16                             |
|                           | 192.168.1.104/24 fe80::fd43:1a37:b31b:9788/64 |
| Inital Check In           | 2017-11-22 11:36:47.4171802 -0500 EST         |
|                           | m=+7.606503201                                |
| Last Check In             | 2017-11-22 12:26:50.1984432 -0500 EST         |
|                           | m=+3010.387766201                             |
| Agent Version             | 0.5.0 Beta                                    |
| Agent Build               | nonRelease                                    |
| Agent Wait Time           | 30s                                           |
| Agent Wait Time Skew      | 5                                             |
| Agent Message Padding Max | 4096                                          |
| Agent Max Retries         | 7                                             |
| Agent Failed Logins       | 0                                             |
+---------------------------+-----------------------------------------------+
```

## set
The `set` command is used to provide the agent with instructions on controlling itself and/or its configuration. There are several control types to include:
* [maxretry](#maxretry)
* [padding](#padding)
* [skew](#skew)
* [sleep](#sleep)

## shell
The `shell` command is used to task the agent to run a command on the host. It is important to note that program must be in the path. This allows you to specify what shell you want to run your command in or if you just want to run the executable. For instance, `ping.exe` is in typically in the %PATH% variable on Windows and works _without_ specifying `cmd.exe`. However, the `ver` command is not an executable in the %PATH% and therefore _must_ be run from `cmd.exe`.

Example using ping:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» shell  ping 8.8.8.8
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» [-]Created job DTBnkIfnus for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
[+]Results for job DTBnkIfnus

Pinging 8.8.8.8 with 32 bytes of data:
Reply from 8.8.8.8: bytes=32 time=23ms TTL=54
Reply from 8.8.8.8: bytes=32 time=368ms TTL=54
Reply from 8.8.8.8: bytes=32 time=26ms TTL=54
Reply from 8.8.8.8: bytes=32 time=171ms TTL=54

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 23ms, Maximum = 368ms, Average = 147ms
```
Example running `ver` _without_ `cmd.exe:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» shell ver
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» [-]Created job iOMPERNYGT for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
[+]Results for job iOMPERNYGT
exec: "ver": executable file not found in %PATH%
```

Example running `ver` _with_ `cmd.exe`:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» shell cmd.exe /c ver
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» [-]Created job IxVXgyIkhS for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
[+]Results for job IxVXgyIkhS

Microsoft Windows [Version 10.0.16299.64]
```

### maxretry
The `maxretry` control type is used to change the _maximum_ number of failed login an agent will allow before the agent quits. For the sake of this conversation, a login means establishing contact with a Merlin Server and receiving no errors. The default is 7. There is no response on the CLI after the instruction has been provided to the agent. You can verify the setting was changed using the `agent info` command.

Example:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» set maxretry 50
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» [-]Created job utpISXXXbl for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
```

### padding
The `padding` control type is used to change the _maximum_ size of a message's padding. A random value between 0 and the maximum padding value is selected on a per message basis and added to the end of each message. This is used in an attempt to evade detection when a program looks for messages with same size beaconing out. The default is 4096. There is no response on the CLI after the instruction has been provided to the agent. You can verify the setting was changed using the `agent info` command.

Example:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» set padding 8192
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» [-]Created job wlGTwgtqNx for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
```

### skew
The `skew` command is used to introduce a jitter or skew to the agent sleep time to keep traffic from occurring at exact time intervals.

Example:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» set skew 5
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» [-]Created job lyYQdxckTY for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]»
```

### sleep
The `sleep` control type is used to change the amount of time that an agent will sleep before checking in again. The default is 30 seconds. The values provided to this command are written in a time format. For example, `30s` is 30 seconds and `60m` is 60 minutes. There is no response on the CLI after the instruction has been provided to the agent. You can verify the setting was changed using the `agent info` command.

Example:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» set sleep 15s
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» [-]Created job npMYqwASOD for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
```

## kill
The `kill` control type instructs the agent to exit or die. There is no response on the CLI after the instruction has been provided to the agent. This command is also an alias for agent -> control -> <agent ID> -> kill. This is the shortest way to quickly kill an agent.

```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» kill
Merlin» [-]Created job goaRNhTVTT for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
```

## main
The `main` command is used to leave the Agent menu and return back to the [Main menu](https://github.com/Ne0nd0g/merlin/wiki/Merlin-Server-Main-Menu). It is an alias for the [back](#back) command.

Example:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» main
Merlin»
```

## exit
The `exit` command is used to exit out of the Merlin Server application. This is also an alias for the `quit` command.

## quit
The `quit` command is used to exit out of the Merlin Server application. This is also an alias for the `exit` command.

## upload
The `upload` command is used to upload a file _from_ the Merlin server _to_ the host where the Merlin agent is running. The command is called by proving the location of the file on the Merlin server followed by the location to save the file on the host where the Merlin agent is running.
Example:
```
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» upload C:\SysinternalsSuite\PsExec.exe C:\Windows\PsExec.exe
Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]» [-]Created job vXJsZdZLPP for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
```

## help
The `help` command prints the Merlin Server usage information. 
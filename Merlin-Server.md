# Merlin Server

## Commands
This section details the commands that can be run from command line on Merlin Server. Hit the tab key at any point to see a list of available commands or options.

>Merlin Server is configured with tab completion to help finding and filling in commands.

### agent
***
The `agent` command is used to interact with Merlin Agents. In most cases, the `agent` command is followed by a sub-command and then the agent's identifier. The agent identifiers are UUID version 4 strings. _The identifiers are long, but they can easily be filled in using Merlin's tab completion_. This ensures limited typing is required. 

Available agent sub-command are:
* [list](#list)
* [info](#info)
* [cmd](#cmd)
* [control](#control)
* [kill](#kill)

#### list
The `list` command is used to provide a list of all the available agents.

```
Merlin» agent list

+--------------------------------------+---------------+-----------------+-----------+-----------+
|              AGENT GUID              |   PLATFORM    |      USER       |   HOST    | TRANSPORT |
+--------------------------------------+---------------+-----------------+-----------+-----------+
| 54a20389-4f8a-4e3f-9f8e-a0f686ce529e |  linux/amd64  |     root        | kali      |  HTTP/2   |
| c1090dbc-f2f7-4d90-a241-86e0c0217786 | windows/amd64 |   ACME\Dade     | WIN-7PD32 |  HTTP/2   |
| 6af7d4a1-170f-43b7-a107-758f7855e6ba | darwin/amd64  |   nikon         | nikon-mac |  HTTP/2   |
+--------------------------------------+---------------+-----------------+-----------+-----------+
```
#### info
The `info` command is used to get information about a specific agent.
Example:
```
Merlin» agent info c1090dbc-f2f7-4d90-a241-86e0c0217786

+---------------------------+-----------------------------------------------+
| ID                        | c1090dbc-f2f7-4d90-a241-86e0c0217786          |
| Platform                  | windows                                       |
| Architecture              | amd64                                         |
| UserName                  | ACME\Dade                                     |
| User GUID                 | S-1-5-21-988272595-2747325887-1861723304-1002 |
| Hostname                  | WIN-7PD32                                     |
| Process ID                | 12184                                         |
| Inital Check In           | 2017-11-22 11:36:47.4171802 -0500 EST         |
|                           | m=+7.606503201                                |
| Last Check In             | 2017-11-22 12:26:50.1984432 -0500 EST         |
|                           | m=+3010.387766201                             |
| Agent Version             | 0.1.2                                         |
| Agent Build               | 9e95f25445ac83599365ebb92fe58ae2502759bd      |
| Agent Wait Time           | 30s                                           |
| Agent Message Padding Max | 4096                                          |
| Agent Max Retries         | 7                                             |
| Agent Failed Logins       | 0                                             |
+---------------------------+-----------------------------------------------+
```
#### cmd
The `cmd` command is used to task the agent to run a command on the host. It is important to note that program must be in the path. This allows you to specify what shell you want to run your command in or if you just want to run the executable. For instance, `ping.exe` is in typically in the %PATH% variable on Windows and works _without_ specifying `cmd.exe`. However, the `ver` command is not an executable in the %PATH% and therefore _must_ be run from `cmd.exe`.

Example using ping:
```
Merlin» agent cmd c1090dbc-f2f7-4d90-a241-86e0c0217786 ping 8.8.8.8
Merlin» [-]Created job DTBnkIfnus for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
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
Merlin» agent cmd c1090dbc-f2f7-4d90-a241-86e0c0217786 ver
Merlin» [-]Created job iOMPERNYGT for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
[+]Results for job iOMPERNYGT
exec: "ver": executable file not found in %PATH%
```

Example running `ver` _with_ `cmd.exe`:
```
Merlin» agent cmd c1090dbc-f2f7-4d90-a241-86e0c0217786 cmd /c ver
Merlin» [-]Created job IxVXgyIkhS for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
[+]Results for job IxVXgyIkhS

Microsoft Windows [Version 10.0.16299.64]
```

#### control
The `control` sub-command is used to provide the agent with instructions on controlling itself and/or its configuration. There are several control types to include:
* [sleep](#sleep)
* [kill](#agent-kill)
* [padding](#padding)
* [maxretry](#maxretry)
##### sleep
The `sleep` control type is used to change the amount of time that an agent will sleep before checking in again. The default is 30 seconds. The values provided to this command are written in a time format. For example, `30s` is 30 seconds and `60m` is 60 minutes. There is no response on the CLI after the instruction has been provided to the agent. You can verify the setting was changed using the `agent info` command.

Example:
```
Merlin» agent control c1090dbc-f2f7-4d90-a241-86e0c0217786 sleep 15s
Merlin» [-]Created job npMYqwASOD for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
```

##### agent-kill
The `kill` control type instructs the agent to exit or die. There is no response on the CLI after the instruction has been provided to the agent. This command is also an alias for agent -> kill -> <agent ID>

Example:
```
Merlin» agent control c1090dbc-f2f7-4d90-a241-86e0c0217786 kill
Merlin» [-]Created job gKqQnLEBLI for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
```

##### padding
The `padding` control type is used to change the _maximum_ size of a message's padding. A random value between 0 and the maximum padding value is selected on a per message basis and added to the end of each message. This is used in an attempt to evade detection when a program looks for messages with same size beaconing out. The default is 4096. There is no response on the CLI after the instruction has been provided to the agent. You can verify the setting was changed using the `agent info` command.
Example:
```
Merlin» agent control c1090dbc-f2f7-4d90-a241-86e0c0217786 padding 8192
Merlin» [-]Created job wlGTwgtqNx for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
```
##### maxretry
The `maxretry` control type is used to change the _maximum_ number of failed login an agent will allow before the agent quits. For the sake of this conversation, a login means establishing contact with a Merlin Server and receiving no errors. The default is 7. There is no response on the CLI after the instruction has been provided to the agent. You can verify the setting was changed using the `agent info` command.
Example:
```
Merlin» agent control c1090dbc-f2f7-4d90-a241-86e0c0217786 maxretry 50
Merlin» [-]Created job utpISXXXbl for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
```
### kill
The `kill` control type instructs the agent to exit or die. There is no response on the CLI after the instruction has been provided to the agent. This command is also an alias for agent -> control -> <agent ID> -> kill. This is the shortest way to quickly kill an agent.

```
Merlin» agent kill c1090dbc-f2f7-4d90-a241-86e0c0217786
Merlin» [-]Created job goaRNhTVTT for agent c1090dbc-f2f7-4d90-a241-86e0c0217786
```
### exit
The `exit` command is used to exit out of the Merlin Server application. This is also an alias for the `quit` command.

### quit
The `quit` command is used to exit out of the Merlin Server application. This is also an alias for the `exit` command.

### help
The `help` command prints the Merlin Server usage information. 
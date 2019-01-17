# Frequently Asked Questions (FAQ)

***

### When I double click the pre-compiled Windows agent binary, nothing happens.

The pre-compiled Merlin Agent for Windows is compiled with an option that prevents the program from showing. Double clicking the `merlinAgent-Windows-x64.exe` file will launch the agent and it will connect to the hard coded URL (default is `https://127.0.0.1:443/`). The agent will eventually die once it fails to contact the server. Options include recompiling merlinAgent with the hard coded URL of your server or running it from the command line using the `-url` flag to specify your server. View the [Building or Running from Source](https://github.com/Ne0nd0g/merlin/wiki/Building-or-Running-from-Source) wiki page for details on compiling the agent. Additionally, the agent can be compiled without the `-H=windowsgui` so that it doesn't disappear when executed by double clicking the file.

***
### I get errors when trying to compile Merlin.

The biggest contributor I see for getting errors while compiling is forgetting to ensure the `GOPATH` environment variable is set. View the [Building or Running from Source](https://github.com/Ne0nd0g/merlin/wiki/Building-or-Running-from-Source) wiki page for details on ensuring the environment is configured properly.

***
### The `cd` command doesn't work

The `cd` command, along with pipes `|` and redirectors `<`/`>` are functions of a shell. By default, Merlin only executes programs in the host's PATH variable. In order to use the `cd` command, you must first specify the shell (i.e `/bin/bash`) so that you can use its `cd` function. `cd` isn't an executable program and therefore will not work on it's own. 

When running a Merlin agent on a Linux host, use the `-c` flag with the shell to effectively change directories and perform some action in that directory. Because Merlin spawns a process for every command, the shell is not persistent or interactive. This request the operator to combine multiple commands together so that they are all in the same context/environment.

Example running multiple commands on Linux:

`Merlin[agent][c1090dbc-f2f7-4d90-a241-86e0c0217786]»shell /bin/sh -c "cd /opt/;mkdir test;cd test;touch new.txt;ls -l"`
***
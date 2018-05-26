# Frequently Asked Questions (FAQ)

***

### When I double click the pre-compiled Windows agent binary, nothing happens.

The pre-compiled Merlin Agent for Windows is compiled with an option that prevents the program from showing. Double clicking the `merlinAgent-Windows-x64.exe` file will launch the agent and it will connect to the hard coded URL (default is `https://127.0.0.1:443/`). The agent will eventually die once it fails to contact the server. Options include recompiling merlinAgent with the hard coded URL of your server or running it from the command line using the `-url` flag to specify your server. View the [Building or Running from Source](https://github.com/Ne0nd0g/merlin/wiki/Building-or-Running-from-Source) wiki page for details on compiling the agent. Additionally, the agent can be compiled without the `-H=windowsgui` so that it doesn't disappear when executed by double clicking the file.

***
### I get errors when trying to compile Merlin.

The biggest contributor I see for getting errors while compiling is forgetting to ensure the `GOPATH` environment variable is set. View the [Building or Running from Source](https://github.com/Ne0nd0g/merlin/wiki/Building-or-Running-from-Source) wiki page for details on ensuring the environment is configured properly.

***
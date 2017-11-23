# Building Merlin

The Merlin Server and Merlin Agent can be compiled from source using Golang's `go build` command. Additionally, Merlin has a Makefile that can be used to build and/or package the application from source.

>Make sure your GOPATH environment variable is set.


Some examples of building Merlin with Make include:

* `make` - Compile both the Merlin Server and Merlin Agent into executables for Windows, Linux, and MacOS
* `make windows` - Compile both the Merlin Server and Merlin Agent into executables for _just_ Windows
* `make server-windows` - Compile the Merlin Server into an executable for Windows
* `make agent-windows` - Compile the Merlin Agent into an executable for Windows
* `make distro` - Compile and package Merlin Server and Merlin agent into compressed files for distrobution

> The string `windows` can be replaced with either `linux` or `darwin` to target a specific platform

## Hardcoded C2 server
By default, the Merlin Agent is configured to connect to the Merlin Server at `https://127.0.0.1:443/`. The target URL can be changed at runtime by using the `-url` flag. Alternatively, Merlin Agent can be compiled to use a different target URL to prevent from having to specify one at run time. To compile Merlin Agent with a different target URL, use the `-X main.URL=https://merlin.acme.com:443/` within the `-ldflags` when using `go build`.

Example:
`go build -ldflags "-X main.URL=https://merlin.acme.com:443/" -o merlinAgent.exe cmd/merlinagent/main.go`

## Merlin Agent - Windows
The release versions of Merlin Agent are compiled with an extra `-ldflags` option that is used to launch the agent into a window that is not visible to the end user. This is useful during the post exploitation phase when the victim user should see a window for the running Merlin Agent. This is done by using the `-H=windowsgui` flag during compile time. To keep the Merlin Agent window visible during execution, either compile the agent _without_ this flag or run the agent from source.

Example:
`go build -ldflags "-H=windowsgui" -o merlinAgent.exe cmd/merlinagent/main.go`
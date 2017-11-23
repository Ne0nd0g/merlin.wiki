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
# Merlin
<a href="https://github.com/Ne0nd0g/merlin"><img src="https://i.imgur.com/4iKuvuj.jpg" align="middle" height="30%" width="30%"></a>

Merlin is a post-exploit Command & Control (C2) tool, also known as a Remote Access Tool (RAT), that communicates using the HTTP/2 protocol. This tool was the result of my work evaluating HTTP/2 in a paper titled [_Practical Approach to Detecting and Preventing Web Application Attacks over HTTP/2_](https://www.sans.org/reading-room/whitepapers/protocols/practical-approach-detecting-preventing-web-application-attacks-http-2-36877). Merlin is also my first attempts at learning [Golang](https://golang.org/).

>This tool is intended to be used during research and authorized testing.

[![asciicast](https://asciinema.org/a/166722.png)](https://asciinema.org/a/166722&speed=2)

## Cross-Compile
Another advantage of Merlin is that is cross-platform. Both the Merlin Server and Agent can easily be compiled to run on a multitude of operating systems to include `windows`, `linux`, `darwin`, `solaris`, `freebsd`, `ARM`, `MIPS`, or `android`. A list of platforms that Go is capable of cross-compiling for can be found [here](https://golang.org/doc/install/source#environment). Instructions on building Merlin from source can be found on the [Building](https://github.com/Ne0nd0g/merlin/wiki/Building) Wiki page.

## Evasion
One aim of the tool is to provide evasion capabilities by leveraging the HTTP/2 protocol. Because the protocol is not understood by many technologies, it should more easily bypass inspection or detection activities. 


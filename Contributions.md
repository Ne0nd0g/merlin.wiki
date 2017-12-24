# Getting Started
Go is slightly unique due to the way it imports packages. Simply forking Merlin and getting to work will result in problems due to imports. The proper way to work with a Go repository after forking it is:
1. Grab Merlin into your GOPATH `go get github.com/Ne0nd0g/merlin`
2. Rename the current origin remote to upstream `git remote rename origin upstream`
3. Add your fork as origin `git remote add origin https://github.com/<your user name>/merlin`

An excelent blog post by [Scott Mansfield](https://github.com/ScottMansfield) can be found [here](https://blog.sgmansfield.com/2016/06/working-with-forks-in-go/).

# Pull Requests
* Pull requests (PR) should be submitted to the `dev` branch
* Be sure to pull down any changes from `dev` prior to creating a PR
* All pull request will require a review and approval prior to being accepted and merged into `dev`
* Ensure all code is free from spelling and grammatical errors
* Ensure code passes `golint`
* Ensure code compiles without errors

# Contributors
Thank you to everyone that has contributed to Merlin. Your contributions help keep Merlin great and valuable.

* [@ahhh](https://github.com/ahhh)
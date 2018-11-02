# Issuing Agent Commands
This page covers some of the intricacies and pitfalls when issuing commands to a Merlin agent from the Merlin Server


### Shell Environment
When issuing a command to an agent from the server, the agent will execute the provided binary file for the program you specified and also pass along any arguments you provide. For instance, the command below will execute the `whoami` binary and pass `/PRIV /FO CSV` as arguments:

  `Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]» cmd whoami /PRIV /FO CSV`

This will work because `whoami` is an executable program located at `C:\Windows\System32\whoami.exe`. The, `whoami` command was executed outside of a shell environment like `cmd.exe` or `powershell.exe`.

If you try to issue the `dir` command (shown below) to the agent, it will fail because `dir` is not an executable program on the Operating System.

```
Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]» cmd dir
[-]Created job vlvFoFtXYQ for agent 21a0fc5f-14ad-4c43-b41e-57eab1feb0e1
Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]» [+]Results for job vlvFoFtXYQ
[!]exec: "dir": executable file not found in %PATH%
```
In order to execute `dir`, you must provide executable of the shell environment where that command resides.

`Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]» cmd cmd.exe /c dir`

The pipe and redirection characters `|` , `>` , and `<` , are functions of a shell environment. If you want to use them, you must preface your command with a shell. Review [Issue 30](https://github.com/Ne0nd0g/merlin/issues/30) for additional details.

For Linux, an example would be:

  `Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]»cmd bash -c "cat /etc/passwd | grep root"`

### Quoted Arguments
When running a command on an agent from the server, the provided arguments are passed to executable that was called. As long as there are no special characters (i.e `\` , `&` , `;` , `|` , `>` , `<` etc.) the command will be processed fine.

For example, this command will work fine because it does not have any special characters:

  `Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]» cmd powershell.exe Get-Service -Name win* -Exclude WinRM`

However, this command **WILL** fail because of the `|` symbol. The command will still execute, but will stop processing everything after the `|` symbol.

  `Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]» cmd powershell.exe Get-Service -Name win* -Exclude WinRM | fl`

To circumvent this, enclose the entire argument in quotes. The outer most quotes will be removed when the arguments are passed and any inner quotes will remain. The argument can enclosed in double quotes or single quotes. The command be executed in both of these ways:

  `Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]» cmd powershell.exe "Get-Service -Name win* -Exclude WinRM | fl"`

  OR

  `Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]» cmd powershell.exe "Get-Service -Name "win*" -Exclude "WinRM" | fl"`

  OR

  `Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]» cmd powershell.exe 'Get-Service -Name 'win*' -Exclude 'WinRM' | fl'`


### Escape Sequence
Following along with the Quoted Arguments section above, the `\` symbol will be interpreted as an escape sequence. This is beneficial because it can be used to escape other characters like the pipe symbol, `|` . However, it can work against you when working with Windows file paths and the arguments are not enclosed in quotes.

This command will fail because the `\` itself needs to escaped. Notice the error message shows `C:WindowsSystem32`:

  ```
Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]» shell cmd.exe /c C:\Windows\System32
[-]Created job hBYxRfaRBG for agent 21a0fc5f-14ad-4c43-b41e-57eab1feb0e1
Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]» [+]Results for job hBYxRfaRBG
[+]'C:WindowsSystem32' is not recognized as an internal or external command,
operable program or batch file.
[!]exit status 1
  ```
To correctly issue the command either escape the `\` or enclose the commands in quotes:

  `Merlin[agent][21a0fc5f-14ad-4c43-b41e-57eab1feb0e1]» cmd cmd.exe /c dir C:\\Windows\\System32`

  OR

  ``
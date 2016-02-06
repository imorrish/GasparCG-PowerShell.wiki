Welcome to the GasparCG-PowerShell wiki!
This project contains PowerShell utilities, Modules and advice to help automate CasparCG with Windows PowerShell
Introduction to automating CasparCG with Windows Powershell.

Two things you need to get started.

1. Enable running of .PS1 script files. To do this, from the Start menu type _Powershell_, right click on the result and "Run As Administrator". Then type _Set-ExecutionPolicy RemoteSigned_
2. Download CasparCGNetConnector files from https://github.com/mcdikki/CasparCGNetConnector/tree/master/CasparCGNETConnector/bin/Release and place them in your \Documents\WindowsPowerShell directory

You can then connect to a CasparCG server using these simple commands in a PowerShell window"

`add-type -path 'C:\Users\Imorrish\Documents\WindowsPowerShell\CasparCGNETConnector.dll' `

`$casparcg = new-object "CasparCGNETConnector.CasparCGConnection"`

`$casparcg.connect("videopc",5250) `

`$casparcg.sendCommand("play 1-1 ARISE_HeyO")`

`$casparcg.close()`


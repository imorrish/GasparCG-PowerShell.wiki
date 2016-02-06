I have created a PowerShell module with cmdlets. Create a directory under \documents\WindowsPowerShell\Modules called CasparCG and copy the .psd1 and .psm1 files into it.

Example code

`add-type -path 'C:\Users\Imorrish\Documents\WindowsPowerShell\CasparCGNETConnector.dll' `

`Install-Module casparcg`

`$casparcg = new-object "CasparCGNETConnector.CasparCGConnection"`

`$casparcg.connect("videopc",5250)`

`$Cut = [CasparCGNETConnector.CasparCGTransition]::New("CUT", 200)`

`$PlayColourTunnel = New-PlayCommand -channel 1 -layer 1 -media "Video1" -looping $False -transition $Cut`

`$PlayColourTunnel.execute([ref]$casparcg)`

`$PlayColourTunnel.getResponse()`


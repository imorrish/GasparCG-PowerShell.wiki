Very early days. GitHub project for DLL https://github.com/imorrish/atemlib
Download https://github.com/imorrish/atemlib/blob/master/SwitcherLib/bin/Debug/SwitcherLib.dll to documents\Windows PowerShell directory and try the following code...

`add-type -path 'C:\Users\IAN\Documents\GitHub\atemlib\SwitcherLib\bin\Debug\SwitcherLib.dll'`

`$atem = New-Object SwitcherLib.Switcher("192.168.1.240")`

`$atem.Connect()`

`$stils = $atem.GetStills()`

`$stils.Count`

`$stils`

`$program = new-object SwitcherLib.Switcher+ProgramInput`

`$program.inputId`

`$preview = new-object SwitcherLib.Switcher+PreviewInput`

`$preview.inputId`

`$atem.Cut()`

`$start-sleep 5`

`$atem.AutoTransition()`



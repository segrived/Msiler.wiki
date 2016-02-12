## Follow mode
When enabled, listing will be updated when caret position is changed. Feature disabled by default and can be enabled by "Follow mode" checkbow below listing. Can slightly decrease performance.

At this time this feature works only for C#.

![Follow mode](http://i.imgur.com/PCVnPh7.gif)

## PDB files processing
When enabled, Msiler will read information from PDB files and display source lines associated with instuctions. 

If source code was changed after building, extension can display invalid source code. Rebuilding should fix this issue.

Enabled by default, can increate listing generation time.

![PDB example](http://i.imgur.com/pKOy2LU.png)

## Show instuction bytes
When enabled, extension will read instruction bytes. Disabled by default, can increase generation time.

![Instruction bytes example](http://i.imgur.com/7GmFUCf.png)

## Show number in different bases with tooltip
![Number in dec, hex, octal, binary](http://i.imgur.com/uhYTd3l.png)

## IL Instructions Help windows
![IL Help](http://i.imgur.com/u7IxToE.png)
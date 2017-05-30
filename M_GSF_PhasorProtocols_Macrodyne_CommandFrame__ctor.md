# CommandFrame Constructor (DeviceCommand)
 

Creates a new <a href="T_GSF_PhasorProtocols_Macrodyne_CommandFrame">CommandFrame</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommandFrame(
	<a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> command
)
```

**VB**<br />
``` VB
Public Sub New ( 
	command As <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a>
)
```

**C++**<br />
``` C++
public:
CommandFrame(
	<a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> command
)
```

**F#**<br />
``` F#
new : 
        command : <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> -> CommandFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.CommandFrame = function(command);
```


#### Parameters
&nbsp;<dl><dt>command</dt><dd>Type: <a href="T_GSF_PhasorProtocols_DeviceCommand">GSF.PhasorProtocols.DeviceCommand</a><br />The <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> for this <a href="T_GSF_PhasorProtocols_Macrodyne_CommandFrame">CommandFrame</a>.</dd></dl>

## Remarks
This constructor is used by a consumer to generate an Macrodyne command frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_CommandFrame">CommandFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_Macrodyne_CommandFrame__ctor">CommandFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />
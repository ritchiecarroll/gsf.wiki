# CommandFrame Constructor (UInt64, DeviceCommand)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEEE1344_CommandFrame">CommandFrame</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommandFrame(
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ulong</a> idCode,
	<a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> command
)
```

**VB**<br />
``` VB
Public Sub New ( 
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ULong</a>,
	command As <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a>
)
```

**C++**<br />
``` C++
public:
CommandFrame(
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">unsigned long long</a> idCode, 
	<a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> command
)
```

**F#**<br />
``` F#
new : 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">uint64</a> * 
        command : <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> -> CommandFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEE1344.CommandFrame = function(idCode, command);
```


#### Parameters
&nbsp;<dl><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The ID code of this <a href="T_GSF_PhasorProtocols_IEEE1344_CommandFrame">CommandFrame</a>.</dd><dt>command</dt><dd>Type: <a href="T_GSF_PhasorProtocols_DeviceCommand">GSF.PhasorProtocols.DeviceCommand</a><br />The <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> for this <a href="T_GSF_PhasorProtocols_IEEE1344_CommandFrame">CommandFrame</a>.</dd></dl>

## Remarks
This constructor is used by a consumer to generate an IEEE 1344 command frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEE1344_CommandFrame">CommandFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEEE1344_CommandFrame__ctor">CommandFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344 Namespace</a><br />
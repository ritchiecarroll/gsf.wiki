# CommandFrame Constructor (UInt16, DeviceCommand, Byte)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommandFrame(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> idCode,
	<a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> command,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> version
)
```

**VB**<br />
``` VB
Public Sub New ( 
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	command As <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a>,
	version As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>
)
```

**C++**<br />
``` C++
public:
CommandFrame(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> idCode, 
	<a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> command, 
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> version
)
```

**F#**<br />
``` F#
new : 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        command : <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> * 
        version : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> -> CommandFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.CommandFrame = function(idCode, command, version);
```


#### Parameters
&nbsp;<dl><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The ID code of this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a>.</dd><dt>command</dt><dd>Type: <a href="T_GSF_PhasorProtocols_DeviceCommand">GSF.PhasorProtocols.DeviceCommand</a><br />The <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> for this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame</a>.</dd><dt>version</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />IEC 61850-90-5 revision number.</dd></dl>

## Remarks
This constructor is used by a consumer to generate an IEC 61850-90-5 command frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame">CommandFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEC61850_90_5_CommandFrame__ctor">CommandFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />
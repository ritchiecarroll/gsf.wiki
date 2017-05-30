# CommonFrameHeader Constructor (Byte[], Int32, ProtocolVersion, ConfigurationFrame)
 

Creates a new <a href="T_GSF_PhasorProtocols_Macrodyne_CommonFrameHeader">CommonFrameHeader</a> from given *buffer*.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommonFrameHeader(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex,
	<a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">ProtocolVersion</a> protocolVersion,
	<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a> configurationFrame
)
```

**VB**<br />
``` VB
Public Sub New ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	protocolVersion As <a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">ProtocolVersion</a>,
	configurationFrame As <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a>
)
```

**C++**<br />
``` C++
public:
CommonFrameHeader(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex, 
	<a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">ProtocolVersion</a> protocolVersion, 
	<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a>^ configurationFrame
)
```

**F#**<br />
``` F#
new : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        protocolVersion : <a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">ProtocolVersion</a> * 
        configurationFrame : <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a> -> CommonFrameHeader
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.CommonFrameHeader = function(buffer, startIndex, protocolVersion, configurationFrame);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer that contains data to parse.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start index into buffer where valid data begins.</dd><dt>protocolVersion</dt><dd>Type: <a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">GSF.PhasorProtocols.Macrodyne.ProtocolVersion</a><br />Macrodyne protocol to use for parsing.</dd><dt>configurationFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">GSF.PhasorProtocols.Macrodyne.ConfigurationFrame</a><br />Configuration frame, if available.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="Overload_GSF_PhasorProtocols_Macrodyne_CommonFrameHeader__ctor">CommonFrameHeader Overload</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />
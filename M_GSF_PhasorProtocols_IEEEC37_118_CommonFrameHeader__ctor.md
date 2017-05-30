# CommonFrameHeader Constructor (ConfigurationFrame1, FrameType, UInt16, Ticks)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEEEC37_118_CommonFrameHeader">CommonFrameHeader</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommonFrameHeader(
	<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a> configurationFrame,
	<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a> typeID,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> idCode,
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**VB**<br />
``` VB
Public Sub New ( 
	configurationFrame As <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>,
	typeID As <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a>,
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	timestamp As <a href="T_GSF_Ticks">Ticks</a>
)
```

**C++**<br />
``` C++
public:
CommonFrameHeader(
	<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>^ configurationFrame, 
	<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a> typeID, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> idCode, 
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**F#**<br />
``` F#
new : 
        configurationFrame : <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a> * 
        typeID : <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a> * 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> -> CommonFrameHeader
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEEC37_118.CommonFrameHeader = function(configurationFrame, typeID, idCode, timestamp);
```


#### Parameters
&nbsp;<dl><dt>configurationFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">GSF.PhasorProtocols.IEEEC37_118.ConfigurationFrame1</a><br />IEEE C37.118 <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a> if available.</dd><dt>typeID</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">GSF.PhasorProtocols.IEEEC37_118.FrameType</a><br />The IEEE C37.118 specific frame type of this frame.</dd><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The ID code of this frame.</dd><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The timestamp of this frame.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEEC37_118_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEEEC37_118_CommonFrameHeader__ctor">CommonFrameHeader Overload</a><br /><a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118 Namespace</a><br />
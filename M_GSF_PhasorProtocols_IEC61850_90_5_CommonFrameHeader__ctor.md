# CommonFrameHeader Constructor (ConfigurationFrame, FrameType, UInt16, Ticks, String, Int32, UInt32)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader">CommonFrameHeader</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommonFrameHeader(
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationFrame">ConfigurationFrame</a> configurationFrame,
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a> typeID,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> idCode,
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> msvID = null,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> asduCount = 1,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> configurationRevision = 1
)
```

**VB**<br />
``` VB
Public Sub New ( 
	configurationFrame As <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationFrame">ConfigurationFrame</a>,
	typeID As <a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a>,
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	Optional msvID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional asduCount As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 1,
	Optional configurationRevision As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a> = 1
)
```

**C++**<br />
``` C++
public:
CommonFrameHeader(
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationFrame">ConfigurationFrame</a>^ configurationFrame, 
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a> typeID, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> idCode, 
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ msvID = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> asduCount = 1, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> configurationRevision = 1
)
```

**F#**<br />
``` F#
new : 
        configurationFrame : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationFrame">ConfigurationFrame</a> * 
        typeID : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a> * 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        ?msvID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?asduCount : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?configurationRevision : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> 
(* Defaults:
        let _msvID = defaultArg msvID null
        let _asduCount = defaultArg asduCount 1
        let _configurationRevision = defaultArg configurationRevision 1
*)
-> CommonFrameHeader
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.CommonFrameHeader = function(configurationFrame, typeID, idCode, timestamp, msvID, asduCount, configurationRevision);
```


#### Parameters
&nbsp;<dl><dt>configurationFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationFrame">GSF.PhasorProtocols.IEC61850_90_5.ConfigurationFrame</a><br />IEC 61850-90-5 <a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_ConfigurationFrame">ConfigurationFrame</a> if available.</dd><dt>typeID</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">GSF.PhasorProtocols.IEC61850_90_5.FrameType</a><br />The IEC 61850-90-5 specific frame type of this frame.</dd><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The ID code of this frame.</dd><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The timestamp of this frame.</dd><dt>msvID (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />MSVID to use for this frame, if any.</dd><dt>asduCount (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />ASDU count.</dd><dt>configurationRevision (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Configuration revision.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader__ctor">CommonFrameHeader Overload</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />
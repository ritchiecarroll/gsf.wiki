# ConfigurationFrame Constructor (UInt16, Ticks, UInt16, LineFrequency, Ticks, String)
 

Creates a new <a href="T_GSF_PhasorProtocols_FNET_ConfigurationFrame">ConfigurationFrame</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationFrame(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> idCode,
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> frameRate,
	<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> nominalFrequency,
	<a href="T_GSF_Ticks">Ticks</a> timeOffset,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> stationName
)
```

**VB**<br />
``` VB
Public Sub New ( 
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	frameRate As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	nominalFrequency As <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>,
	timeOffset As <a href="T_GSF_Ticks">Ticks</a>,
	stationName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
ConfigurationFrame(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> idCode, 
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> frameRate, 
	<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> nominalFrequency, 
	<a href="T_GSF_Ticks">Ticks</a> timeOffset, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ stationName
)
```

**F#**<br />
``` F#
new : 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        frameRate : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        nominalFrequency : <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> * 
        timeOffset : <a href="T_GSF_Ticks">Ticks</a> * 
        stationName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> ConfigurationFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.FNET.ConfigurationFrame = function(idCode, timestamp, frameRate, nominalFrequency, timeOffset, stationName);
```


#### Parameters
&nbsp;<dl><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The ID code of this <a href="T_GSF_PhasorProtocols_FNET_ConfigurationFrame">ConfigurationFrame</a>.</dd><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented by this <a href="T_GSF_PhasorProtocols_FNET_ConfigurationFrame">ConfigurationFrame</a>.</dd><dt>frameRate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The defined frame rate of this <a href="T_GSF_PhasorProtocols_FNET_ConfigurationFrame">ConfigurationFrame</a>.</dd><dt>nominalFrequency</dt><dd>Type: <a href="T_GSF_Units_EE_LineFrequency">GSF.Units.EE.LineFrequency</a><br />The nominal <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> of this <a href="T_GSF_PhasorProtocols_FNET_ConfigurationFrame">ConfigurationFrame</a>.</dd><dt>timeOffset</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The time offset of F-NET device in <a href="T_GSF_Ticks">Ticks</a>.</dd><dt>stationName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The station name of the F-NET device.</dd></dl>

## Remarks
This constructor is used by a consumer to generate an F-NET configuration frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FNET_ConfigurationFrame">ConfigurationFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_FNET_ConfigurationFrame__ctor">ConfigurationFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET Namespace</a><br />
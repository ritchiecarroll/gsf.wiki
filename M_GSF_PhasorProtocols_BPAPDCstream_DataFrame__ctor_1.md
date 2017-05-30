# DataFrame Constructor (Ticks, ConfigurationFrame, Byte, UInt16)
 

Creates a new <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataFrame">DataFrame</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DataFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a> configurationFrame,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> packetNumber,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> sampleNumber
)
```

**VB**<br />
``` VB
Public Sub New ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	configurationFrame As <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a>,
	packetNumber As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>,
	sampleNumber As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
)
```

**C++**<br />
``` C++
public:
DataFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a>^ configurationFrame, 
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> packetNumber, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> sampleNumber
)
```

**F#**<br />
``` F#
new : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        configurationFrame : <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a> * 
        packetNumber : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> * 
        sampleNumber : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> DataFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.DataFrame = function(timestamp, configurationFrame, packetNumber, sampleNumber);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented by this <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataFrame">DataFrame</a>.</dd><dt>configurationFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">GSF.PhasorProtocols.BPAPDCstream.ConfigurationFrame</a><br />The <a href="P_GSF_PhasorProtocols_BPAPDCstream_DataFrame_ConfigurationFrame">ConfigurationFrame</a> associated with this <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataFrame">DataFrame</a>.</dd><dt>packetNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />Packet number for this <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataFrame">DataFrame</a>.</dd><dt>sampleNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />Sample number for this <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataFrame">DataFrame</a>.</dd></dl>

## Remarks
This constructor is used by a consumer to generate a BPA PDCstream data frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_DataFrame">DataFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_BPAPDCstream_DataFrame__ctor">DataFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />
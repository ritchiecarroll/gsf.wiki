# ConfigurationFrame Constructor (Ticks, String, UInt16, RevisionNumber, StreamType)
 

Creates a new <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configurationFileName,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> packetsPerSample,
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_RevisionNumber">RevisionNumber</a> revisionNumber,
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_StreamType">StreamType</a> streamType
)
```

**VB**<br />
``` VB
Public Sub New ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	configurationFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	packetsPerSample As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	revisionNumber As <a href="T_GSF_PhasorProtocols_BPAPDCstream_RevisionNumber">RevisionNumber</a>,
	streamType As <a href="T_GSF_PhasorProtocols_BPAPDCstream_StreamType">StreamType</a>
)
```

**C++**<br />
``` C++
public:
ConfigurationFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configurationFileName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> packetsPerSample, 
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_RevisionNumber">RevisionNumber</a> revisionNumber, 
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_StreamType">StreamType</a> streamType
)
```

**F#**<br />
``` F#
new : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        configurationFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        packetsPerSample : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        revisionNumber : <a href="T_GSF_PhasorProtocols_BPAPDCstream_RevisionNumber">RevisionNumber</a> * 
        streamType : <a href="T_GSF_PhasorProtocols_BPAPDCstream_StreamType">StreamType</a> -> ConfigurationFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.ConfigurationFrame = function(timestamp, configurationFileName, packetsPerSample, revisionNumber, streamType);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented by this <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a>.</dd><dt>configurationFileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The required external BPA PDCstream INI based configuration file.</dd><dt>packetsPerSample</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />Number of packets per sample.</dd><dt>revisionNumber</dt><dd>Type: <a href="T_GSF_PhasorProtocols_BPAPDCstream_RevisionNumber">GSF.PhasorProtocols.BPAPDCstream.RevisionNumber</a><br />Defines the <a href="P_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame_RevisionNumber">RevisionNumber</a> for this BPA PDCstream configuration frame.</dd><dt>streamType</dt><dd>Type: <a href="T_GSF_PhasorProtocols_BPAPDCstream_StreamType">GSF.PhasorProtocols.BPAPDCstream.StreamType</a><br />Defines the <a href="P_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame_StreamType">StreamType</a> for this BPA PDCstream configuration frame.</dd></dl>

## Remarks

This constructor is used by a consumer to generate a BPA PDCstream configuration frame.

If you are going to create multiple data packets set *packetsPerSample* to a number greater than one. This will only start becoming necessary if you start hitting data size limits imposed by the nature of the transport protocol.


## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame__ctor">ConfigurationFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />
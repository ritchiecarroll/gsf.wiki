# CommonFrameHeader Constructor (Boolean, Boolean, ConfigurationFrame, Byte[], Int32, Int32)
 

Creates a new <a href="T_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader">CommonFrameHeader</a> from given *buffer*.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommonFrameHeader(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> parseWordCountFromByte,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> usePhasorDataFileFormat,
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a> configFrame,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parseWordCountFromByte As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	usePhasorDataFileFormat As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	configFrame As <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
CommonFrameHeader(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> parseWordCountFromByte, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> usePhasorDataFileFormat, 
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a>^ configFrame, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
new : 
        parseWordCountFromByte : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        usePhasorDataFileFormat : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        configFrame : <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> CommonFrameHeader
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.CommonFrameHeader = function(parseWordCountFromByte, usePhasorDataFileFormat, configFrame, buffer, startIndex, length);
```


#### Parameters
&nbsp;<dl><dt>parseWordCountFromByte</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Defines flag that interprets word count in packet header from a byte instead of a word.</dd><dt>usePhasorDataFileFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Defines flag that determines if source data is in the Phasor Data File Format (i.e., a DST file).</dd><dt>configFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">GSF.PhasorProtocols.BPAPDCstream.ConfigurationFrame</a><br />Previously parsed configuration frame, if available.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer that contains data to parse.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start index into buffer where valid data begins.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Maximum length of valid data from start index.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="Overload_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader__ctor">CommonFrameHeader Overload</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />
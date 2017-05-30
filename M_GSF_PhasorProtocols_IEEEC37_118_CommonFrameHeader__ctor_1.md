# CommonFrameHeader Constructor (ConfigurationFrame1, Byte[], Int32)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEEEC37_118_CommonFrameHeader">CommonFrameHeader</a> from given *buffer*.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommonFrameHeader(
	<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a> configurationFrame,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex
)
```

**VB**<br />
``` VB
Public Sub New ( 
	configurationFrame As <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
CommonFrameHeader(
	<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>^ configurationFrame, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex
)
```

**F#**<br />
``` F#
new : 
        configurationFrame : <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> CommonFrameHeader
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEEC37_118.CommonFrameHeader = function(configurationFrame, buffer, startIndex);
```


#### Parameters
&nbsp;<dl><dt>configurationFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">GSF.PhasorProtocols.IEEEC37_118.ConfigurationFrame1</a><br />IEEE C37.118 <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a> if already parsed.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer that contains data to parse.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start index into buffer where valid data begins.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEEC37_118_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEEEC37_118_CommonFrameHeader__ctor">CommonFrameHeader Overload</a><br /><a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118 Namespace</a><br />
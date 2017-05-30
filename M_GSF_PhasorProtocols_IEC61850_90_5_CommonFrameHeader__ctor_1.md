# CommonFrameHeader Constructor (ConfigurationFrame, Boolean, Boolean, Boolean, Boolean, Boolean, AngleFormat, Byte[], Int32, Int32)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader">CommonFrameHeader</a> from given *buffer*.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommonFrameHeader(
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationFrame">ConfigurationFrame</a> configurationFrame,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useETRConfiguration,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> guessConfiguration,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> parseRedundantASDUs,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ignoreSignatureValidationFailures,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ignoreSampleSizeValidationFailures,
	<a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> angleFormat,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**VB**<br />
``` VB
Public Sub New ( 
	configurationFrame As <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationFrame">ConfigurationFrame</a>,
	useETRConfiguration As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	guessConfiguration As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	parseRedundantASDUs As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	ignoreSignatureValidationFailures As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	ignoreSampleSizeValidationFailures As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	angleFormat As <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
CommonFrameHeader(
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationFrame">ConfigurationFrame</a>^ configurationFrame, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> useETRConfiguration, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> guessConfiguration, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> parseRedundantASDUs, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ignoreSignatureValidationFailures, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ignoreSampleSizeValidationFailures, 
	<a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> angleFormat, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
new : 
        configurationFrame : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationFrame">ConfigurationFrame</a> * 
        useETRConfiguration : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        guessConfiguration : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        parseRedundantASDUs : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ignoreSignatureValidationFailures : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ignoreSampleSizeValidationFailures : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        angleFormat : <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> CommonFrameHeader
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.CommonFrameHeader = function(configurationFrame, useETRConfiguration, guessConfiguration, parseRedundantASDUs, ignoreSignatureValidationFailures, ignoreSampleSizeValidationFailures, angleFormat, buffer, startIndex, length);
```


#### Parameters
&nbsp;<dl><dt>configurationFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationFrame">GSF.PhasorProtocols.IEC61850_90_5.ConfigurationFrame</a><br />IEC 61850-90-5 <a href="P_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader_ConfigurationFrame">ConfigurationFrame</a> if already parsed.</dd><dt>useETRConfiguration</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if system should find associated ETR file using MSVID with same name for configuration.</dd><dt>guessConfiguration</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if system should try to guess at a possible configuration given payload size.</dd><dt>parseRedundantASDUs</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if system should expose redundantly parsed ASDUs.</dd><dt>ignoreSignatureValidationFailures</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if system should ignore checksum signature validation errors.</dd><dt>ignoreSampleSizeValidationFailures</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if system should ignore sample size validation errors.</dd><dt>angleFormat</dt><dd>Type: <a href="T_GSF_PhasorProtocols_AngleFormat">GSF.PhasorProtocols.AngleFormat</a><br />Allows customization of the angle parsing format.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer that contains data to parse.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start index into buffer where valid data begins.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Maximum length of valid data from offset.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader__ctor">CommonFrameHeader Overload</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />
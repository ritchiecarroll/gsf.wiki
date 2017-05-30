# FrameParser.ParseCommonHeader Method 
 

Parses a common header instance that implements <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader(TTypeIdentifier)</a> for the output type represented in the binary image.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> ParseCommonHeader(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**VB**<br />
``` VB
Protected Overrides Function ParseCommonHeader ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	offset As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)
```

**C++**<br />
``` C++
protected:
virtual <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ ParseCommonHeader(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
) override
```

**F#**<br />
``` F#
abstract ParseCommonHeader : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> 
override ParseCommonHeader : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>> 
```

**JavaScript**<br />
``` JavaScript
function ParseCommonHeader(buffer, offset, length);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer containing data to parse.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Offset index into buffer that represents where to start parsing.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Maximum length of valid data from offset.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />The <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader(TTypeIdentifier)</a> which includes a type ID for the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> to be parsed.

## Remarks

Derived classes need to provide a common header instance (i.e., class that implements <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader(TTypeIdentifier)</a>) for the output types; this will primarily include an ID of the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> that the data image represents. This parsing is only for common header information, actual parsing will be handled by output type via its <a href="M_GSF_Parsing_ISupportBinaryImage_ParseBinaryImage">ParseBinaryImage(Byte[], Int32, Int32)</a> method. This header image should also be used to add needed complex state information about the output type being parsed if needed.

If there is not enough buffer available to parse common header (as determined by *length*), return null. Also, if the protocol allows frame length to be determined at the time common header is being parsed and there is not enough buffer to parse the entire frame, it will be optimal to prevent further parsing by returning null.


## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />
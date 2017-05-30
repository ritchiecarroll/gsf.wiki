# PacketParser.ParseCommonHeader Method 
 

Returns an <a href="T_GSF_Historian_Packets_PacketCommonHeader">PacketCommonHeader</a> object.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>> ParseCommonHeader(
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
) As <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>)
```

**C++**<br />
``` C++
protected:
virtual <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>>^ ParseCommonHeader(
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
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a>> 
override ParseCommonHeader : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a>> 
```

**JavaScript**<br />
``` JavaScript
function ParseCommonHeader(buffer, offset, length);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer containing data to parse.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Offset index into *buffer* that represents where to start parsing.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Maximum length of valid data from *offset*.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a>(<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>)<br />A <a href="T_GSF_Historian_Packets_PacketCommonHeader">PacketCommonHeader</a> object parsed from the *buffer*, or `null` if not enough buffer is available..

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_PacketParser">PacketParser Class</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />
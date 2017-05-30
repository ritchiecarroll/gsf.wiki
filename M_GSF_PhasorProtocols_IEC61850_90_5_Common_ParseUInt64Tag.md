# Common.ParseUInt64Tag Method 
 

Validates and parses 8-byte length sample value tag.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ulong</a> ParseUInt64Tag(
	this <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a> tag,
	ref <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ParseUInt64Tag ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	tag As <a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a>,
	ByRef index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ULong</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">unsigned long long</a> ParseUInt64Tag(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a> tag, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% index
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ParseUInt64Tag : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        tag : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a> * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">uint64</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.Common.ParseUInt64Tag = function(buffer, tag, index);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer containing sampled value.</dd><dt>tag</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">GSF.PhasorProtocols.IEC61850_90_5.SampledValueTag</a><br />Sampled value tag to parse.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start index of buffer where tag length begins - will be auto-incremented.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a><br />\[Missing <returns> documentation for "M:GSF.PhasorProtocols.IEC61850_90_5.Common.ParseUInt64Tag(System.Byte[],GSF.PhasorProtocols.IEC61850_90_5.SampledValueTag,System.Int32@)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_Common">Common Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />
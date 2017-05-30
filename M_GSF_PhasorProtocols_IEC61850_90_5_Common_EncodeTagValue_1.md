# Common.EncodeTagValue Method (String, SampledValueTag, Byte[], Int32)
 

Encodes string based sampled value tag.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void EncodeTagValue(
	this <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value,
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a> tag,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	ref <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub EncodeTagValue ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	tag As <a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	ByRef index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void EncodeTagValue(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value, 
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a> tag, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% index
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member EncodeTagValue : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        tag : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.Common.EncodeTagValue = function(value, tag, buffer, index);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String to encode - null string will be encoded as empty string.</dd><dt>tag</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">GSF.PhasorProtocols.IEC61850_90_5.SampledValueTag</a><br />Sampled value tag to encode.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer to hold encoded sampled value.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start index of buffer where tag will begin - will be auto-incremented.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_Common">Common Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEC61850_90_5_Common_EncodeTagValue">EncodeTagValue Overload</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />
# Common.EncodeTagLength Method (UInt16, SampledValueTag, Byte[], Int32)
 

Encodes sampled value tag with only a 16-bit length.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void EncodeTagLength(
	this <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> length,
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a> tag,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	ref <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub EncodeTagLength ( 
	length As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	tag As <a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	ByRef index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void EncodeTagLength(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> length, 
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a> tag, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% index
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member EncodeTagLength : 
        length : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        tag : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.Common.EncodeTagLength = function(length, tag, buffer, index);
```


#### Parameters
&nbsp;<dl><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />Value to encode.</dd><dt>tag</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">GSF.PhasorProtocols.IEC61850_90_5.SampledValueTag</a><br />Sampled value tag to encode.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer to hold encoded sampled value.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start index of buffer where tag will begin - will be auto-incremented.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_Common">Common Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEC61850_90_5_Common_EncodeTagLength">EncodeTagLength Overload</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />
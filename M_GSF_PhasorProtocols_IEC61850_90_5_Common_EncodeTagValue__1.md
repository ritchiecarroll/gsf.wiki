# Common.EncodeTagValue(*T*) Method (*T*, SampledValueTag, Byte[], Int32)
 

Encodes primitive type sampled value tag.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void EncodeTagValue<T>(
	this T value,
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a> tag,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	ref <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
where T : struct, new(), <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub EncodeTagValue(Of T As {Structure, New, <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>}) ( 
	value As T,
	tag As <a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	ByRef index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T>
where T : value class, gcnew(), <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>
static void EncodeTagValue(
	T value, 
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a> tag, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% index
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member EncodeTagValue : 
        value : 'T * 
        tag : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">SampledValueTag</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref -> unit  when 'T : struct, new() and <a href="http://msdn2.microsoft.com/en-us/library/tyz9cd4z" target="_blank">IConvertible</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />Value to encode.</dd><dt>tag</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEC61850_90_5_SampledValueTag">GSF.PhasorProtocols.IEC61850_90_5.SampledValueTag</a><br />Sampled value tag to encode.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer to hold encoded sampled value.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start index of buffer where tag will begin - will be auto-incremented.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:GSF.PhasorProtocols.IEC61850_90_5.Common.EncodeTagValue``1(``0,GSF.PhasorProtocols.IEC61850_90_5.SampledValueTag,System.Byte[],System.Int32@)"\]</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_Common">Common Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEC61850_90_5_Common_EncodeTagValue">EncodeTagValue Overload</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />
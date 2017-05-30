# Common.CopyImage Method (ISupportBinaryImage, Byte[], Int32)
 

This is a common optimized block copy function for any kind of data.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void CopyImage(
	this <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> channel,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] destination,
	ref <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub CopyImage ( 
	channel As <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>,
	destination As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	ByRef index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void CopyImage(
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>^ channel, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ destination, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% index
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member CopyImage : 
        channel : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> * 
        destination : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Common.CopyImage = function(channel, destination, index);
```


#### Parameters
&nbsp;<dl><dt>channel</dt><dd>Type: <a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a><br />Source channel with BinaryImage data to copy.</dd><dt>destination</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Destination buffer to hold copied buffer data.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index into *destination* buffer to begin copy. Index is automatically incremented by <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a>.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
This function automatically advances index for convenience.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Common">Common Class</a><br /><a href="Overload_GSF_PhasorProtocols_Common_CopyImage">CopyImage Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />
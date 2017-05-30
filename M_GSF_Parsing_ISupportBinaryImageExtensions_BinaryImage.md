# ISupportBinaryImageExtensions.BinaryImage Method 
 

Returns a binary image of an object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] BinaryImage(
	this <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> imageSource
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function BinaryImage ( 
	imageSource As <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ BinaryImage(
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>^ imageSource
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member BinaryImage : 
        imageSource : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.Parsing.ISupportBinaryImageExtensions.BinaryImage = function(imageSource);
```


#### Parameters
&nbsp;<dl><dt>imageSource</dt><dd>Type: <a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a><br /><a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> source.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />A binary image of an object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*imageSource* cannot be null.</td></tr></table>

## Remarks
This is a convenience method. It is often optimal to use <a href="M_GSF_Parsing_ISupportBinaryImage_GenerateBinaryImage">GenerateBinaryImage(Byte[], Int32)</a> directly using a common buffer instead of always allocating new buffers.

## See Also


#### Reference
<a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
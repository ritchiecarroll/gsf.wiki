# ISupportBinaryImageExtensions.CopyBinaryImageToStream Method 
 

Copies binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void CopyBinaryImageToStream(
	this <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> imageSource,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub CopyBinaryImageToStream ( 
	imageSource As <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>,
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void CopyBinaryImageToStream(
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>^ imageSource, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member CopyBinaryImageToStream : 
        imageSource : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Parsing.ISupportBinaryImageExtensions.CopyBinaryImageToStream = function(imageSource, stream);
```


#### Parameters
&nbsp;<dl><dt>imageSource</dt><dd>Type: <a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a><br /><a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> source.</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Destination <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*imageSource* cannot be null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
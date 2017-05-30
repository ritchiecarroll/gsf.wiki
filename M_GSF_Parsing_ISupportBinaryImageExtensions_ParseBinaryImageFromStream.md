# ISupportBinaryImageExtensions.ParseBinaryImageFromStream Method 
 

Parses binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ParseBinaryImageFromStream(
	this <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> imageSource,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ParseBinaryImageFromStream ( 
	imageSource As <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>,
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ParseBinaryImageFromStream(
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>^ imageSource, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ParseBinaryImageFromStream : 
        imageSource : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Parsing.ISupportBinaryImageExtensions.ParseBinaryImageFromStream = function(imageSource, stream);
```


#### Parameters
&nbsp;<dl><dt>imageSource</dt><dd>Type: <a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a><br /><a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> source.</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Source <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of bytes parsed from the *stream*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*imageSource* cannot be null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
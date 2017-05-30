# BitmapExtensions.Resize Method (Image, Size)
 

Returns a resized <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> image of the original.

**Namespace:**&nbsp;<a href="N_GSF_Drawing">GSF.Drawing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> Resize(
	this <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a> originalImage,
	<a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">Size</a> newSize
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Resize ( 
	originalImage As <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a>,
	newSize As <a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">Size</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>^ Resize(
	<a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a>^ originalImage, 
	<a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">Size</a> newSize
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Resize : 
        originalImage : <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a> * 
        newSize : <a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">Size</a> -> <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Drawing.BitmapExtensions.Resize = function(originalImage, newSize);
```


#### Parameters
&nbsp;<dl><dt>originalImage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">System.Drawing.Image</a><br />The original <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> image to be resized.</dd><dt>newSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">System.Drawing.Size</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/bfwt6fe5" target="_blank">Size</a> to which the original image is to be resized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> instance.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Examples
This example shows how to resize an image: 
```
using System;
using GSF.Drawing;
using System.Drawing;

class Program
{
    static void Main(string[] args)
    {
        // Load the original image.
        Bitmap original = (Bitmap)Bitmap.FromFile("Original.jpg");
        // Resize the original image.
        Bitmap originalResized = original.Resize(new Size(800, 600));
        // Save the resized image to file.
        originalResized.Save("OriginalResized.jpg");

        // Clean-up.
        original.Dispose();
        originalResized.Dispose();

        Console.ReadLine();
    }
}
```


## See Also


#### Reference
<a href="T_GSF_Drawing_BitmapExtensions">BitmapExtensions Class</a><br /><a href="Overload_GSF_Drawing_BitmapExtensions_Resize">Resize Overload</a><br /><a href="N_GSF_Drawing">GSF.Drawing Namespace</a><br />
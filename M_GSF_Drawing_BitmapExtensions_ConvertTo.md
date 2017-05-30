# BitmapExtensions.ConvertTo Method (Image, ImageFormat)
 

Converts a <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> image to the specified <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a>.

**Namespace:**&nbsp;<a href="N_GSF_Drawing">GSF.Drawing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> ConvertTo(
	this <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a> originalImage,
	<a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a> newFormat
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ConvertTo ( 
	originalImage As <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a>,
	newFormat As <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>^ ConvertTo(
	<a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a>^ originalImage, 
	<a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a>^ newFormat
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ConvertTo : 
        originalImage : <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a> * 
        newFormat : <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a> -> <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Drawing.BitmapExtensions.ConvertTo = function(originalImage, newFormat);
```


#### Parameters
&nbsp;<dl><dt>originalImage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">System.Drawing.Image</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> image to be converted.</dd><dt>newFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">System.Drawing.Imaging.ImageFormat</a><br />The new <a href="http://msdn2.microsoft.com/en-us/library/z6x43tyt" target="_blank">ImageFormat</a> of the image.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> instance.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Examples
This example shows how to convert the format of an image: 
```
using System;
using System.Drawing;
using System.Drawing.Imaging;
using GSF.Drawing;

class Program
{
    static void Main(string[] args)
    {
        // Load the original image.
        Bitmap original = (Bitmap)Bitmap.FromFile("Original.jpg");
        // Convert the original image.
        Bitmap originalGif = original.ConvertTo(ImageFormat.Gif);
        // Save the converted image to file.
        originalGif.Save("OriginalGif.gif");

        // Clean-up.
        original.Dispose();
        originalGif.Dispose();

        Console.ReadLine();
    }
}
```


## See Also


#### Reference
<a href="T_GSF_Drawing_BitmapExtensions">BitmapExtensions Class</a><br /><a href="Overload_GSF_Drawing_BitmapExtensions_ConvertTo">ConvertTo Overload</a><br /><a href="N_GSF_Drawing">GSF.Drawing Namespace</a><br />
# BitmapExtensions.Crop Method (Image, Rectangle, Boolean)
 

Returns a cropped <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> image of the original.

**Namespace:**&nbsp;<a href="N_GSF_Drawing">GSF.Drawing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> Crop(
	this <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a> originalImage,
	<a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a> croppedArea,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> disposeOriginal
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Crop ( 
	originalImage As <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a>,
	croppedArea As <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a>,
	disposeOriginal As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a>^ Crop(
	<a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a>^ originalImage, 
	<a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a> croppedArea, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> disposeOriginal
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Crop : 
        originalImage : <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a> * 
        croppedArea : <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a> * 
        disposeOriginal : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Drawing.BitmapExtensions.Crop = function(originalImage, croppedArea, disposeOriginal);
```


#### Parameters
&nbsp;<dl><dt>originalImage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">System.Drawing.Image</a><br />The original <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> image to be cropped.</dd><dt>croppedArea</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">System.Drawing.Rectangle</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/1zk39146" target="_blank">Rectangle</a> area of the original image to be cropped.</dd><dt>disposeOriginal</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the original image is to be disposed after cropping it; otherwise false.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/4e7y164x" target="_blank">Bitmap</a> instance.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/k7e7b2kd" target="_blank">Image</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Examples
This example shows how to crop an image and dispose the original image that was cropped: 
```
using System;
using System.Drawing;
using GSF.Drawing;

class Program
{
    static void Main(string[] args)
    {
        // Load original, crop it, and dispose original.
        using (Bitmap cropped = ((Bitmap)Bitmap.FromFile("Original.jpg")).Crop(new Rectangle(0, 0, 300, 300), true))
        {
            // Save the cropped image to file.
            cropped.Save("OriginalCropped.jpg");
        }

        Console.ReadLine();
    }
}
```


## See Also


#### Reference
<a href="T_GSF_Drawing_BitmapExtensions">BitmapExtensions Class</a><br /><a href="Overload_GSF_Drawing_BitmapExtensions_Crop">Crop Overload</a><br /><a href="N_GSF_Drawing">GSF.Drawing Namespace</a><br />
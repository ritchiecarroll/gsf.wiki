# RadiusPacket Constructor (Byte[], Int32, Int32)
 

Initializes a new instance of the <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Communication_Radius">GSF.Communication.Radius</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public RadiusPacket(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] binaryImage,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**VB**<br />
``` VB
Public Sub New ( 
	binaryImage As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
RadiusPacket(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ binaryImage, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
new : 
        binaryImage : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> RadiusPacket
```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Radius.RadiusPacket = function(binaryImage, startIndex, length);
```


#### Parameters
&nbsp;<dl><dt>binaryImage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Binary image to be used for initializing <a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket</a>.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0-based starting index of initialization data in the *binaryImage*.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Valid number of bytes in *binaryImage* from *startIndex*.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_Radius_RadiusPacket">RadiusPacket Class</a><br /><a href="Overload_GSF_Communication_Radius_RadiusPacket__ctor">RadiusPacket Overload</a><br /><a href="N_GSF_Communication_Radius">GSF.Communication.Radius Namespace</a><br />
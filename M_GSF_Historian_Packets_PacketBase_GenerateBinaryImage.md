# PacketBase.GenerateBinaryImage Method 
 

Generates binary image of the packet and copies it into the given buffer, for <a href="P_GSF_Historian_Packets_PacketBase_BinaryLength">BinaryLength</a> bytes.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> GenerateBinaryImage(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex
)
```

**VB**<br />
``` VB
Public MustOverride Function GenerateBinaryImage ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> GenerateBinaryImage(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex
) abstract
```

**F#**<br />
``` F#
abstract GenerateBinaryImage : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
function GenerateBinaryImage(buffer, startIndex);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer used to hold generated binary image of the source object.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0-based starting index in the *buffer* to start writing.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of bytes written to the *buffer*.

#### Implements
<a href="M_GSF_Parsing_ISupportBinaryImage_GenerateBinaryImage">ISupportBinaryImage.GenerateBinaryImage(Byte[], Int32)</a><br />

## Remarks
Implementers should validate *startIndex* and <a href="P_GSF_Historian_Packets_PacketBase_BinaryLength">BinaryLength</a> against *buffer* length. The <a href="M_GSF_ArrayExtensions_ValidateParameters__1">ValidateParameters(T)(T[], Int32, Int32)</a> method can be used to perform this validation.

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_PacketBase">PacketBase Class</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />
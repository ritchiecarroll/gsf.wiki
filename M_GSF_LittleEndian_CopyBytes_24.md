# LittleEndian.CopyBytes Method (UInt64, Byte)
 

Copies the specified 64-bit unsigned integer value as an array of 8 bytes in the target endian-order to the destination array.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CopyBytes(
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ulong</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>* destination
)
```

**VB**<br />
``` VB

```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CopyBytes(
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">unsigned long long</a> value, 
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>* destination
)
```

**F#**<br />
``` F#

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The number to convert and copy.</dd><dt>destination</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>*<br />The destination buffer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Length of bytes copied into array based on size of *value*.

## See Also


#### Reference
<a href="T_GSF_LittleEndian">LittleEndian Class</a><br /><a href="Overload_GSF_LittleEndian_CopyBytes">CopyBytes Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />
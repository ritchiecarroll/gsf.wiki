# Encoding7Bit.WriteInt15 Method (Byte, Int16)
 

Writes the 7-bit encoded value to the provided stream.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> WriteInt15(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>* stream,
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value1
)
```

**VB**<br />
``` VB

```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> WriteInt15(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>* stream, 
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value1
)
```

**F#**<br />
``` F#

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>*<br />the stream</dd><dt>value1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />the value to write. Cannot be negative</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of bytes required to store the value

## See Also


#### Reference
<a href="T_GSF_Encoding7Bit">Encoding7Bit Class</a><br /><a href="Overload_GSF_Encoding7Bit_WriteInt15">WriteInt15 Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />
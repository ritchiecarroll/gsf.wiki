# Encoding7Bit.WriteInt15 Method (Byte[], Int32, Int16)
 

Writes the 7-bit encoded value to the provided stream.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void WriteInt15(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] stream,
	ref <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> position,
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value1
)
```

**VB**<br />
``` VB
Public Shared Sub WriteInt15 ( 
	stream As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	ByRef position As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	value1 As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
)
```

**C++**<br />
``` C++
public:
static void WriteInt15(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ stream, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% position, 
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value1
)
```

**F#**<br />
``` F#
static member WriteInt15 : 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        position : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref * 
        value1 : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Encoding7Bit.WriteInt15 = function(stream, position, value1);
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />the stream</dd><dt>position</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />a reference parameter to the starting position. This field will be updated. when the function returns</dd><dt>value1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />the value to write</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Encoding7Bit">Encoding7Bit Class</a><br /><a href="Overload_GSF_Encoding7Bit_WriteInt15">WriteInt15 Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />
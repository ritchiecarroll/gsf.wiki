# Encoding7Bit.WriteInt15 Method (Action(Byte), Int16)
 

Writes the 7-bit encoded value to the provided stream.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void WriteInt15(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>> stream,
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value1
)
```

**VB**<br />
``` VB
Public Shared Sub WriteInt15 ( 
	stream As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>),
	value1 As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
)
```

**C++**<br />
``` C++
public:
static void WriteInt15(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ stream, 
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value1
)
```

**F#**<br />
``` F#
static member WriteInt15 : 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>> * 
        value1 : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Encoding7Bit.WriteInt15 = function(stream, value1);
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>)<br />a delegate to a write byte method</dd><dt>value1</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />the value to write</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Encoding7Bit">Encoding7Bit Class</a><br /><a href="Overload_GSF_Encoding7Bit_WriteInt15">WriteInt15 Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />
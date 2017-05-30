# Encoding7Bit.ReadUInt64 Method (Stream)
 

Reads a 7-bit encoded ulong.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ulong</a> ReadUInt64(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream
)
```

**VB**<br />
``` VB
Public Shared Function ReadUInt64 ( 
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ULong</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">unsigned long long</a> ReadUInt64(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream
)
```

**F#**<br />
``` F#
static member ReadUInt64 : 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">uint64</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Encoding7Bit.ReadUInt64 = function(stream);
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />A stream to read from.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">UInt64</a><br />the value

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/h20bzb5b" target="_blank">EndOfStreamException</a></td><td>Occurs if the end of the stream was reached.</td></tr></table>

## Remarks
This method will check for the end of the stream

## See Also


#### Reference
<a href="T_GSF_Encoding7Bit">Encoding7Bit Class</a><br /><a href="Overload_GSF_Encoding7Bit_ReadUInt64">ReadUInt64 Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />
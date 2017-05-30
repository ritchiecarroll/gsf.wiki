# Encoding7Bit.ReadInt15 Method (Stream)
 

Reads a 7-bit encoded uint.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> ReadInt15(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream
)
```

**VB**<br />
``` VB
Public Shared Function ReadInt15 ( 
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> ReadInt15(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream
)
```

**F#**<br />
``` F#
static member ReadInt15 : 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Encoding7Bit.ReadInt15 = function(stream);
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />A stream to read from.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a><br />the value

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/h20bzb5b" target="_blank">EndOfStreamException</a></td><td>Occurs if the end of the stream was reached.</td></tr></table>

## Remarks
This method will check for the end of the stream

## See Also


#### Reference
<a href="T_GSF_Encoding7Bit">Encoding7Bit Class</a><br /><a href="Overload_GSF_Encoding7Bit_ReadInt15">ReadInt15 Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />
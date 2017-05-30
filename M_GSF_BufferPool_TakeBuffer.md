# BufferPool.TakeBuffer Method 
 

Gets a buffer of at least the specified size from the pool.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] TakeBuffer(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> bufferSize
)
```

**VB**<br />
``` VB
Public Shared Function TakeBuffer ( 
	bufferSize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ TakeBuffer(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> bufferSize
)
```

**F#**<br />
``` F#
static member TakeBuffer : 
        bufferSize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.BufferPool.TakeBuffer = function(bufferSize);
```


#### Parameters
&nbsp;<dl><dt>bufferSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The size, in bytes, of the requested buffer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />A byte array that is the requested size of the buffer.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*bufferSize* cannot be less than zero.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_BufferPool">BufferPool Class</a><br /><a href="N_GSF">GSF Namespace</a><br />
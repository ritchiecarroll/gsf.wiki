# TransportProvider(*T*).SetReceiveBuffer Method 
 

Establishes (or reestablishes) a receive buffer of a given size.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] SetReceiveBuffer(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> size
)
```

**VB**<br />
``` VB
Public Function SetReceiveBuffer ( 
	size As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ SetReceiveBuffer(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> size
)
```

**F#**<br />
``` F#
member SetReceiveBuffer : 
        size : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 

```

**JavaScript**<br />
``` JavaScript
function SetReceiveBuffer(size);
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Desired minimum size of receive buffer.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />New receive buffer.

## See Also


#### Reference
<a href="T_GSF_Communication_TransportProvider_1">TransportProvider(T) Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />
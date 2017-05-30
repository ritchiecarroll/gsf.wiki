# ClientBase.SendAsync Method (Byte[])
 

Sends data to the server asynchronously.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> SendAsync(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] data
)
```

**VB**<br />
``` VB
Public Overridable Function SendAsync ( 
	data As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>^ SendAsync(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ data
)
```

**F#**<br />
``` F#
abstract SendAsync : 
        data : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> 
override SendAsync : 
        data : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> 
```

**JavaScript**<br />
``` JavaScript
function SendAsync(data);
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The binary data that is to be sent.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a><br /><a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> for the asynchronous operation.

## See Also


#### Reference
<a href="T_GSF_Communication_ClientBase">ClientBase Class</a><br /><a href="Overload_GSF_Communication_ClientBase_SendAsync">SendAsync Overload</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />
# ClientBase.OnReceiveDataComplete Method 
 

Raises the <a href="E_GSF_Communication_ClientBase_ReceiveDataComplete">ReceiveDataComplete</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReceiveDataComplete(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] data,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> size
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReceiveDataComplete ( 
	data As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	size As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceiveDataComplete(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ data, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> size
)
```

**F#**<br />
``` F#
abstract OnReceiveDataComplete : 
        data : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        size : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override OnReceiveDataComplete : 
        data : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        size : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceiveDataComplete(data, size);
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Data received from the client.</dd><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of bytes received from the client.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_ClientBase">ClientBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />
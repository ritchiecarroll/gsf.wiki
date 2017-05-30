# TcpClient.OnReceiveDataException Method (Exception)
 

Raises the <a href="E_GSF_Communication_ClientBase_ReceiveDataException">ReceiveDataException</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void OnReceiveDataException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> ex
)
```

**VB**<br />
``` VB
Protected Overrides Sub OnReceiveDataException ( 
	ex As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceiveDataException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ ex
) override
```

**F#**<br />
``` F#
abstract OnReceiveDataException : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
override OnReceiveDataException : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceiveDataException(ex);
```


#### Parameters
&nbsp;<dl><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />Exception to send to <a href="E_GSF_Communication_ClientBase_ReceiveDataException">ReceiveDataException</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_TcpClient">TcpClient Class</a><br /><a href="Overload_GSF_Communication_TcpClient_OnReceiveDataException">OnReceiveDataException Overload</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />
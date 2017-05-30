# ClientBase.OnReceiveData Method 
 

Raises the <a href="E_GSF_Communication_ClientBase_ReceiveData">ReceiveData</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReceiveData(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> size
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReceiveData ( 
	size As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceiveData(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> size
)
```

**F#**<br />
``` F#
abstract OnReceiveData : 
        size : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override OnReceiveData : 
        size : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceiveData(size);
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of bytes received from the client.</dd></dl>

## Remarks
This event is automatically raised by call to <a href="M_GSF_Communication_ClientBase_OnReceiveDataComplete">OnReceiveDataComplete(Byte[], Int32)</a> so that inheritors never need to worry about raising this event. This method is only included here in case any custom client implementations need to explicitly raise this event.

## See Also


#### Reference
<a href="T_GSF_Communication_ClientBase">ClientBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />
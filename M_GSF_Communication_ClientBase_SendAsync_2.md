# ClientBase.SendAsync Method (Object)
 

Sends data to the server asynchronously.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> SendAsync(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> serializableObject
)
```

**VB**<br />
``` VB
Public Overridable Function SendAsync ( 
	serializableObject As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>^ SendAsync(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ serializableObject
)
```

**F#**<br />
``` F#
abstract SendAsync : 
        serializableObject : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> 
override SendAsync : 
        serializableObject : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> 
```

**JavaScript**<br />
``` JavaScript
function SendAsync(serializableObject);
```


#### Parameters
&nbsp;<dl><dt>serializableObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The serializable object that is to be sent.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a><br /><a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> for the asynchronous operation.

## See Also


#### Reference
<a href="T_GSF_Communication_ClientBase">ClientBase Class</a><br /><a href="Overload_GSF_Communication_ClientBase_SendAsync">SendAsync Overload</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />
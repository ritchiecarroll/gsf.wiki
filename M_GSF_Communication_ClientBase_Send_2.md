# ClientBase.Send Method (Object)
 

Sends data to the server synchronously.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Send(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> serializableObject
)
```

**VB**<br />
``` VB
Public Overridable Sub Send ( 
	serializableObject As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
public:
virtual void Send(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ serializableObject
)
```

**F#**<br />
``` F#
abstract Send : 
        serializableObject : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
override Send : 
        serializableObject : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Send(serializableObject);
```


#### Parameters
&nbsp;<dl><dt>serializableObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The serializable object that is to be sent.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_ClientBase">ClientBase Class</a><br /><a href="Overload_GSF_Communication_ClientBase_Send">Send Overload</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />
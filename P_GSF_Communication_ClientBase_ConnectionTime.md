# ClientBase.ConnectionTime Property 
 

Gets the <a href="T_GSF_Units_Time">Time</a> for which the client has been connected to the server.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
public virtual <a href="T_GSF_Units_Time">Time</a> ConnectionTime { get; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>
Public Overridable ReadOnly Property ConnectionTime As <a href="T_GSF_Units_Time">Time</a>
	Get
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
virtual property <a href="T_GSF_Units_Time">Time</a> ConnectionTime {
	<a href="T_GSF_Units_Time">Time</a> get ();
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
abstract ConnectionTime : <a href="T_GSF_Units_Time">Time</a> with get
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
override ConnectionTime : <a href="T_GSF_Units_Time">Time</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_ConnectionTime();

```


#### Property Value
Type: <a href="T_GSF_Units_Time">Time</a>

#### Implements
<a href="P_GSF_Communication_IClient_ConnectionTime">IClient.ConnectionTime</a><br />

## See Also


#### Reference
<a href="T_GSF_Communication_ClientBase">ClientBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />
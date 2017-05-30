# DataListener.Protocol Property 
 

Gets or sets the <a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> to be used for receiving time-series data from the <a href="P_GSF_Historian_DataListener_Server">Server</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a>.Udp)]
public <a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> Protocol { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a>.Udp)>
Public Property Protocol As <a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a>::Udp)]
property <a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> Protocol {
	<a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> get ();
	void set (<a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a>.Udp)>]
member Protocol : <a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Protocol();
function set_Protocol(value);
```


#### Property Value
Type: <a href="T_GSF_Communication_TransportProtocol">TransportProtocol</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is not Tcp or Udp.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_DataListener">DataListener Class</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />
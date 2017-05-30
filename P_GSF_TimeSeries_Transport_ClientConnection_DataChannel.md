# ClientConnection.DataChannel Property 
 

Gets or sets reference to <a href="T_GSF_Communication_UdpServer">UdpServer</a> data channel, attaching to or detaching from events as needed, associated with this <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Communication_UdpServer">UdpServer</a> DataChannel { get; set; }
```

**VB**<br />
``` VB
Public Property DataChannel As <a href="T_GSF_Communication_UdpServer">UdpServer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Communication_UdpServer">UdpServer</a>^ DataChannel {
	<a href="T_GSF_Communication_UdpServer">UdpServer</a>^ get ();
	void set (<a href="T_GSF_Communication_UdpServer">UdpServer</a>^ value);
}
```

**F#**<br />
``` F#
member DataChannel : <a href="T_GSF_Communication_UdpServer">UdpServer</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DataChannel();
function set_DataChannel(value);
```


#### Property Value
Type: <a href="T_GSF_Communication_UdpServer">UdpServer</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
# DataSubscriber.DataChannel Property 
 

Gets or sets reference to <a href="T_GSF_Communication_UdpClient">UdpClient</a> data channel, attaching and/or detaching to events as needed.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="T_GSF_Communication_UdpClient">UdpClient</a> DataChannel { get; set; }
```

**VB**<br />
``` VB
Protected Property DataChannel As <a href="T_GSF_Communication_UdpClient">UdpClient</a>
	Get
	Set
```

**C++**<br />
``` C++
protected:
property <a href="T_GSF_Communication_UdpClient">UdpClient</a>^ DataChannel {
	<a href="T_GSF_Communication_UdpClient">UdpClient</a>^ get ();
	void set (<a href="T_GSF_Communication_UdpClient">UdpClient</a>^ value);
}
```

**F#**<br />
``` F#
member DataChannel : <a href="T_GSF_Communication_UdpClient">UdpClient</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DataChannel();
function set_DataChannel(value);
```


#### Property Value
Type: <a href="T_GSF_Communication_UdpClient">UdpClient</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
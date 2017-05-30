# DataSubscriber.CommandChannel Property 
 

Gets or sets reference to <a href="T_GSF_Communication_TcpClient">TcpClient</a> command channel, attaching and/or detaching to events as needed.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="T_GSF_Communication_IClient">IClient</a> CommandChannel { get; set; }
```

**VB**<br />
``` VB
Protected Property CommandChannel As <a href="T_GSF_Communication_IClient">IClient</a>
	Get
	Set
```

**C++**<br />
``` C++
protected:
property <a href="T_GSF_Communication_IClient">IClient</a>^ CommandChannel {
	<a href="T_GSF_Communication_IClient">IClient</a>^ get ();
	void set (<a href="T_GSF_Communication_IClient">IClient</a>^ value);
}
```

**F#**<br />
``` F#
member CommandChannel : <a href="T_GSF_Communication_IClient">IClient</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_CommandChannel();
function set_CommandChannel(value);
```


#### Property Value
Type: <a href="T_GSF_Communication_IClient">IClient</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
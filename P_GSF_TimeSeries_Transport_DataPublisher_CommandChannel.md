# DataPublisher.CommandChannel Property 
 

Gets or sets reference to <a href="T_GSF_Communication_TcpServer">TcpServer</a> command channel, attaching and/or detaching to events as needed.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="T_GSF_Communication_IServer">IServer</a> CommandChannel { get; set; }
```

**VB**<br />
``` VB
Protected Property CommandChannel As <a href="T_GSF_Communication_IServer">IServer</a>
	Get
	Set
```

**C++**<br />
``` C++
protected:
property <a href="T_GSF_Communication_IServer">IServer</a>^ CommandChannel {
	<a href="T_GSF_Communication_IServer">IServer</a>^ get ();
	void set (<a href="T_GSF_Communication_IServer">IServer</a>^ value);
}
```

**F#**<br />
``` F#
member CommandChannel : <a href="T_GSF_Communication_IServer">IServer</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_CommandChannel();
function set_CommandChannel(value);
```


#### Property Value
Type: <a href="T_GSF_Communication_IServer">IServer</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
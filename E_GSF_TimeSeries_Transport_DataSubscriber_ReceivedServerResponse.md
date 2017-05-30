# DataSubscriber.ReceivedServerResponse Event
 

Occurs when client receives response from the server.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>, <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>>> ReceivedServerResponse
```

**VB**<br />
``` VB
Public Event ReceivedServerResponse As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>, <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>, <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>>^>^ ReceivedServerResponse {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>, <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>, <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>>^>^ value);
}
```

**F#**<br />
``` F#
member ReceivedServerResponse : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>, <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>, <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ReceivedServerResponse(value);
function remove_ReceivedServerResponse(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>, <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>))

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
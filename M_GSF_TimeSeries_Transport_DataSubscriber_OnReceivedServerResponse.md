# DataSubscriber.OnReceivedServerResponse Method 
 

Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_ReceivedServerResponse">ReceivedServerResponse</a> event.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected void OnReceivedServerResponse(
	<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> responseCode,
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> commandCode
)
```

**VB**<br />
``` VB
Protected Sub OnReceivedServerResponse ( 
	responseCode As <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>,
	commandCode As <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>
)
```

**C++**<br />
``` C++
protected:
void OnReceivedServerResponse(
	<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> responseCode, 
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> commandCode
)
```

**F#**<br />
``` F#
member OnReceivedServerResponse : 
        responseCode : <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> * 
        commandCode : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function OnReceivedServerResponse(responseCode, commandCode);
```


#### Parameters
&nbsp;<dl><dt>responseCode</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerResponse">GSF.TimeSeries.Transport.ServerResponse</a><br />Response received from the server.</dd><dt>commandCode</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerCommand">GSF.TimeSeries.Transport.ServerCommand</a><br />Command that the server responded to.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
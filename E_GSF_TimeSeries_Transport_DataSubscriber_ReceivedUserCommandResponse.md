# DataSubscriber.ReceivedUserCommandResponse Event
 

Occurs when client receives message from the server in response to a user command.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs">DataSubscriber.UserCommandArgs</a>> ReceivedUserCommandResponse
```

**VB**<br />
``` VB
Public Event ReceivedUserCommandResponse As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs">DataSubscriber.UserCommandArgs</a>)
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs">DataSubscriber.UserCommandArgs</a>^>^ ReceivedUserCommandResponse {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs">DataSubscriber.UserCommandArgs</a>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs">DataSubscriber.UserCommandArgs</a>^>^ value);
}
```

**F#**<br />
``` F#
member ReceivedUserCommandResponse : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs">DataSubscriber.UserCommandArgs</a>>,
    <a href="T_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs">DataSubscriber.UserCommandArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_ReceivedUserCommandResponse(value);
function remove_ReceivedUserCommandResponse(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs">DataSubscriber.UserCommandArgs</a>)

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
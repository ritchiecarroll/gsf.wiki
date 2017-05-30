# DataPublisher.SendClientResponse Method (Guid, ServerResponse, ServerCommand, String, Object[])
 

Sends response back to specified client with a formatted message.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SendClientResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID,
	<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> response,
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> command,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> formattedStatus,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] args
)
```

**VB**<br />
``` VB
Protected Overridable Function SendClientResponse ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	response As <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>,
	command As <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>,
	formattedStatus As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ParamArray args As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SendClientResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID, 
	<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> response, 
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> command, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ formattedStatus, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ args
)
```

**F#**<br />
``` F#
abstract SendClientResponse : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        response : <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> * 
        command : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        formattedStatus : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        args : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override SendClientResponse : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        response : <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> * 
        command : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        formattedStatus : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        args : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function SendClientResponse(clientID, response, command, formattedStatus, ... args);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of client to send response.</dd><dt>response</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerResponse">GSF.TimeSeries.Transport.ServerResponse</a><br />Server response.</dd><dt>command</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerCommand">GSF.TimeSeries.Transport.ServerCommand</a><br />In response to command.</dd><dt>formattedStatus</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Formatted status message to return.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Arguments for *formattedStatus*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if send was successful; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_DataPublisher_SendClientResponse">SendClientResponse Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
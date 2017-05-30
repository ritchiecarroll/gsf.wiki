# DataPublisher.SendClientResponse Method (Guid, ServerResponse, ServerCommand, String)
 

Sends response back to specified client with a message.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SendClientResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID,
	<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> response,
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> command,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> status
)
```

**VB**<br />
``` VB
Protected Overridable Function SendClientResponse ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	response As <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>,
	command As <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>,
	status As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SendClientResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID, 
	<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> response, 
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> command, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ status
)
```

**F#**<br />
``` F#
abstract SendClientResponse : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        response : <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> * 
        command : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override SendClientResponse : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        response : <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> * 
        command : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function SendClientResponse(clientID, response, command, status);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of client to send response.</dd><dt>response</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerResponse">GSF.TimeSeries.Transport.ServerResponse</a><br />Server response.</dd><dt>command</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerCommand">GSF.TimeSeries.Transport.ServerCommand</a><br />In response to command.</dd><dt>status</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Status message to return.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if send was successful; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_DataPublisher_SendClientResponse">SendClientResponse Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
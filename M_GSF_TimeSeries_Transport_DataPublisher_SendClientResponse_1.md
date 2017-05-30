# DataPublisher.SendClientResponse Method (Guid, ServerResponse, ServerCommand, Byte[])
 

Sends response back to specified client with attached data.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SendClientResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID,
	<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> response,
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> command,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] data
)
```

**VB**<br />
``` VB
Protected Overridable Function SendClientResponse ( 
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	response As <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>,
	command As <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>,
	data As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SendClientResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID, 
	<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> response, 
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> command, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ data
)
```

**F#**<br />
``` F#
abstract SendClientResponse : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        response : <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> * 
        command : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override SendClientResponse : 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        response : <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> * 
        command : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function SendClientResponse(clientID, response, command, data);
```


#### Parameters
&nbsp;<dl><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of client to send response.</dd><dt>response</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerResponse">GSF.TimeSeries.Transport.ServerResponse</a><br />Server response.</dd><dt>command</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerCommand">GSF.TimeSeries.Transport.ServerCommand</a><br />In response to command.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Data to return to client; null if none.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if send was successful; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_DataPublisher_SendClientResponse">SendClientResponse Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
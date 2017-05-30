# DataPublisher.HandleUserCommand Method 
 

Handles custom commands defined by the user of the publisher API.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void HandleUserCommand(
	<a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a> connection,
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> command,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**VB**<br />
``` VB
Protected Overridable Sub HandleUserCommand ( 
	connection As <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>,
	command As <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
protected:
virtual void HandleUserCommand(
	<a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>^ connection, 
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> command, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
abstract HandleUserCommand : 
        connection : <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a> * 
        command : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override HandleUserCommand : 
        connection : <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a> * 
        command : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function HandleUserCommand(connection, command, buffer, startIndex, length);
```


#### Parameters
&nbsp;<dl><dt>connection</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ClientConnection">GSF.TimeSeries.Transport.ClientConnection</a><br />Object representing the connection to the data subscriber.</dd><dt>command</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerCommand">GSF.TimeSeries.Transport.ServerCommand</a><br />The command issued by the subscriber.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The buffer containing the entire message from the subscriber.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The index indicating where to start reading from the buffer to skip past the message header.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The total number of bytes in the message, including the header.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
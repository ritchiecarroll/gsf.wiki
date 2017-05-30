# DataSubscriber.SendServerCommand Method (ServerCommand, String)
 

Sends a server command to the publisher connection with associated *message* data.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SendServerCommand(
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> commandCode,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> message
)
```

**VB**<br />
``` VB
Public Overridable Function SendServerCommand ( 
	commandCode As <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>,
	message As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SendServerCommand(
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> commandCode, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ message
)
```

**F#**<br />
``` F#
abstract SendServerCommand : 
        commandCode : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        message : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override SendServerCommand : 
        commandCode : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        message : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function SendServerCommand(commandCode, message);
```


#### Parameters
&nbsp;<dl><dt>commandCode</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerCommand">GSF.TimeSeries.Transport.ServerCommand</a><br /><a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> to send.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String based command data to send to server.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if *commandCode* transmission was successful; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_DataSubscriber_SendServerCommand">SendServerCommand Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
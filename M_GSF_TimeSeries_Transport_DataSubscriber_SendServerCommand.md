# DataSubscriber.SendServerCommand Method (ServerCommand, Byte[])
 

Sends a server command to the publisher connection.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SendServerCommand(
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> commandCode,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] data = null
)
```

**VB**<br />
``` VB
Public Overridable Function SendServerCommand ( 
	commandCode As <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>,
	Optional data As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>() = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SendServerCommand(
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> commandCode, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ data = nullptr
)
```

**F#**<br />
``` F#
abstract SendServerCommand : 
        commandCode : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        ?data : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 
(* Defaults:
        let _data = defaultArg data null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override SendServerCommand : 
        commandCode : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        ?data : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 
(* Defaults:
        let _data = defaultArg data null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function SendServerCommand(commandCode, data);
```


#### Parameters
&nbsp;<dl><dt>commandCode</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerCommand">GSF.TimeSeries.Transport.ServerCommand</a><br /><a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> to send.</dd><dt>data (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Optional command data to send.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if *commandCode* transmission was successful; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_DataSubscriber_SendServerCommand">SendServerCommand Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
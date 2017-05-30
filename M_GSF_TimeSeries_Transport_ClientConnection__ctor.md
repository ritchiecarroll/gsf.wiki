# ClientConnection Constructor 
 

Creates a new <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a> instance.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ClientConnection(
	<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID,
	<a href="T_GSF_Communication_IServer">IServer</a> commandChannel
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a>,
	clientID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	commandChannel As <a href="T_GSF_Communication_IServer">IServer</a>
)
```

**C++**<br />
``` C++
public:
ClientConnection(
	<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> clientID, 
	<a href="T_GSF_Communication_IServer">IServer</a>^ commandChannel
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a> * 
        clientID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        commandChannel : <a href="T_GSF_Communication_IServer">IServer</a> -> ClientConnection
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.ClientConnection = function(parent, clientID, commandChannel);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_DataPublisher">GSF.TimeSeries.Transport.DataPublisher</a><br />Parent data publisher.</dd><dt>clientID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Client ID of associated connection.</dd><dt>commandChannel</dt><dd>Type: <a href="T_GSF_Communication_IServer">GSF.Communication.IServer</a><br /><a href="T_GSF_Communication_TcpServer">TcpServer</a> command channel used to lookup connection information.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
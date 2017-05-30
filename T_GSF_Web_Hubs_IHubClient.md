# IHubClient Interface
 

Interface that defines needed operations for hub client implementations.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IHubClient : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Interface IHubClient
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public interface class IHubClient : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type IHubClient =  
    interface
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hubs.IHubClient = function();
GSF.Web.Hubs.IHubClient.createInterface('GSF.Web.Hubs.IHubClient');
```

The IHubClient type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_IHubClient_ConnectionID">ConnectionID</a></td><td>
Gets or sets the connection ID of the calling client.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_IHubClient_HubInstance">HubInstance</a></td><td>
Gets or sets reference to SignalR hub instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_IHubClient_LogExceptionFunction">LogExceptionFunction</a></td><td>
Gets or sets delegate to use to log exception messages.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_IHubClient_LogStatusMessageFunction">LogStatusMessageFunction</a></td><td>
Gets or sets delegate to use to log status messages.</td></tr></table>&nbsp;
<a href="#ihubclient-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr></table>&nbsp;
<a href="#ihubclient-interface">Back to Top</a>

## Remarks
This interface is useful for defining classes that should persist per SignalR session.

## See Also


#### Reference
<a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />
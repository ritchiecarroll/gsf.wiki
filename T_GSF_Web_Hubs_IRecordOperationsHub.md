# IRecordOperationsHub Interface
 

Defines an interface for SignalR hubs to indicate support for record operations.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IRecordOperationsHub : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Interface IRecordOperationsHub
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public interface class IRecordOperationsHub : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type IRecordOperationsHub =  
    interface
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hubs.IRecordOperationsHub = function();
GSF.Web.Hubs.IRecordOperationsHub.createInterface('GSF.Web.Hubs.IRecordOperationsHub');
```

The IRecordOperationsHub type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_IRecordOperationsHub_ConnectionID">ConnectionID</a></td><td>
Gets active connection ID from current hub context or assigns one to use.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_IRecordOperationsHub_DataContext">DataContext</a></td><td>
Gets <a href="T_GSF_Web_Model_DataContext">DataContext</a> created for this IRecordOperationsHub implementation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_IRecordOperationsHub_RecordOperationsCache">RecordOperationsCache</a></td><td>
Gets <a href="P_GSF_Web_Hubs_IRecordOperationsHub_RecordOperationsCache">RecordOperationsCache</a> for SignalR hub.</td></tr></table>&nbsp;
<a href="#irecordoperationshub-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr></table>&nbsp;
<a href="#irecordoperationshub-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />
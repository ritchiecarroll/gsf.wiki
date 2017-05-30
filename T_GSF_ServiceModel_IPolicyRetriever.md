# IPolicyRetriever Interface
 

Defines a web service interface to allow policy retrieval for cross-domain access from Silverlight and Flash browser controls.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>]
public interface IPolicyRetriever
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>>
Public Interface IPolicyRetriever
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>]
public interface class IPolicyRetriever
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>>]
type IPolicyRetriever =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceModel.IPolicyRetriever = function();
GSF.ServiceModel.IPolicyRetriever.createInterface('GSF.ServiceModel.IPolicyRetriever');
```

The IPolicyRetriever type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_IPolicyRetriever_GetFlashPolicy">GetFlashPolicy</a></td><td>
Gets policy stream for Flash applications.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceModel_IPolicyRetriever_GetSilverlightPolicy">GetSilverlightPolicy</a></td><td>
Gets policy stream for Silverlight applications.</td></tr></table>&nbsp;
<a href="#ipolicyretriever-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />
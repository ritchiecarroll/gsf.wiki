# IHostedHttpHandler Interface
 

Defines an HTTP handler for self-hosted <a href="T_GSF_Web_Hosting_WebServer">WebServer</a> instances.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IHostedHttpHandler
```

**VB**<br />
``` VB
Public Interface IHostedHttpHandler
```

**C++**<br />
``` C++
public interface class IHostedHttpHandler
```

**F#**<br />
``` F#
type IHostedHttpHandler =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.IHostedHttpHandler = function();
GSF.Web.Hosting.IHostedHttpHandler.createInterface('GSF.Web.Hosting.IHostedHttpHandler');
```

The IHostedHttpHandler type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hosting_IHostedHttpHandler_UseClientCache">UseClientCache</a></td><td>
Determines if client cache should be enabled for rendered handler content.</td></tr></table>&nbsp;
<a href="#ihostedhttphandler-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_IHostedHttpHandler_GetContentHash">GetContentHash</a></td><td>
Gets hash of response content based on any *request* parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_IHostedHttpHandler_ProcessRequestAsync">ProcessRequestAsync</a></td><td>
Enables processing of HTTP web requests by a custom handler that implements the IHostedHttpHandler interface.</td></tr></table>&nbsp;
<a href="#ihostedhttphandler-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br />
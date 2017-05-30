# SelfHostingService.ServiceHost Property 
 

Gets the <a href="http://msdn2.microsoft.com/en-us/library/bb515827" target="_blank">WebServiceHost</a> hosting the web service.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a> ServiceHost { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ServiceHost As <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a>^ ServiceHost {
	<a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a>^ get () sealed;
}
```

**F#**<br />
``` F#
abstract ServiceHost : <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a> with get
override ServiceHost : <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_ServiceHost();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a>

#### Implements
<a href="P_GSF_ServiceModel_ISelfHostingService_ServiceHost">ISelfHostingService.ServiceHost</a><br />

## Remarks
By default, the ServiceHost only has <a href="http://msdn2.microsoft.com/en-us/library/bb343916" target="_blank">WebHttpBinding</a> endpoint at the <a href="P_GSF_ServiceModel_SelfHostingService_Endpoints">Endpoints</a>. Additional endpoints can be added to the ServiceHost when <a href="E_GSF_ServiceModel_SelfHostingService_ServiceHostCreated">ServiceHostCreated</a> event is fired.

## See Also


#### Reference
<a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService Class</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />
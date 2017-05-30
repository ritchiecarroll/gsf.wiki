# SelfHostingService.Endpoints Property 
 

Gets or sets a semicolon delimited list of URIs where the web service can be accessed.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> Endpoints { get; set; }
```

**VB**<br />
``` VB
Public Property Endpoints As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ Endpoints {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value) sealed;
}
```

**F#**<br />
``` F#
abstract Endpoints : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
override Endpoints : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Endpoints();
function set_Endpoints(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

#### Implements
<a href="P_GSF_ServiceModel_ISelfHostingService_Endpoints">ISelfHostingService.Endpoints</a><br />

## Remarks
Set Endpoints to a null or empty string to disable web service hosting. Refer to <a href="M_GSF_ServiceModel_Service_CreateServiceBinding">CreateServiceBinding(String, Boolean)</a> for a list of supported URI formats.

## See Also


#### Reference
<a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService Class</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />
# SelfHostingService.AllowedDomainList Property 
 

Gets or sets comma separated list of allowed domains when <a href="P_GSF_ServiceModel_SelfHostingService_AllowCrossDomainAccess">AllowCrossDomainAccess</a> is `true`. Use * for domain wildcards, e.g., *.consoto.com.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> AllowedDomainList { get; set; }
```

**VB**<br />
``` VB
Public Property AllowedDomainList As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ AllowedDomainList {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
member AllowedDomainList : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_AllowedDomainList();
function set_AllowedDomainList(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks
To allow all domains just set this property to "*".

## See Also


#### Reference
<a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService Class</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />
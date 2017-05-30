# SelfHostingService.Singleton Property 
 

Gets or sets a boolean value that indicates whether the <a href="P_GSF_ServiceModel_SelfHostingService_ServiceHost">ServiceHost</a> will use the current instance of the web service for processing requests or base the web service instance creation on <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a> specified in its <a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Singleton { get; set; }
```

**VB**<br />
``` VB
Public Property Singleton As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Singleton {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract Singleton : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
override Singleton : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Singleton();
function set_Singleton(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_ServiceModel_ISelfHostingService_Singleton">ISelfHostingService.Singleton</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService Class</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />
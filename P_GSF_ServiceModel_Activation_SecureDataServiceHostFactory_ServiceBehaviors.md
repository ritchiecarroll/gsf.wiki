# SecureDataServiceHostFactory.ServiceBehaviors Property 
 

Gets or sets the list of <a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a> applied to the service.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>> ServiceBehaviors { get; set; }
```

**VB**<br />
``` VB
Public Property ServiceBehaviors As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>)
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>^>^ ServiceBehaviors {
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>^>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>^>^ value);
}
```

**F#**<br />
``` F#
member ServiceBehaviors : <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ServiceBehaviors();
function set_ServiceBehaviors(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms599118" target="_blank">IServiceBehavior</a>)

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Assigned value cannot be null</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_ServiceModel_Activation_SecureDataServiceHostFactory">SecureDataServiceHostFactory Class</a><br /><a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation Namespace</a><br />
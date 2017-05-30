# DataContext.ConfigureView Method (Type, Type, String, Object)
 

Configures a view establishing user roles based on modeled table *model* and SignalR *hub*.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ConfigureView(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> model,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> hub,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> routeID,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> viewBag
)
```

**VB**<br />
``` VB
Public Sub ConfigureView ( 
	model As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	hub As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	routeID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	viewBag As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
public:
void ConfigureView(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ model, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ hub, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ routeID, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ viewBag
)
```

**F#**<br />
``` F#
member ConfigureView : 
        model : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        hub : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        routeID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        viewBag : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ConfigureView(model, hub, routeID, viewBag);
```


#### Parameters
&nbsp;<dl><dt>model</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Modeled database table (or view) type.</dd><dt>hub</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of SignalR hub that implements <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>.</dd><dt>routeID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Route ID for view, if any (e.g., AddNew or ShowDeleted).</dd><dt>viewBag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Current view bag.</dd></dl>

## Remarks
This is normally called from controller before returning view action result. For normal MVC views the common route is "{controller}/{action}/{id}", the {id} of the route is what is requested as the *routeID* parameter. In many use cases this is a primary key or action value for the page, e.g., "ShowDeleted".

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_ConfigureView">ConfigureView Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />
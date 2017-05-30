# DataContext.ConfigureView Method (HttpRequestMessage, Object)
 

Configures a simple view with common view bag parameters.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ConfigureView(
	<a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> request,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> viewBag
)
```

**VB**<br />
``` VB
Public Sub ConfigureView ( 
	request As <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a>,
	viewBag As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
public:
void ConfigureView(
	<a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a>^ request, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ viewBag
)
```

**F#**<br />
``` F#
member ConfigureView : 
        request : <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> * 
        viewBag : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ConfigureView(request, viewBag);
```


#### Parameters
&nbsp;<dl><dt>request</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">System.Net.Http.HttpRequestMessage</a><br />HTTP request message for view used to derive route ID, if any.</dd><dt>viewBag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Current view bag.</dd></dl>

## Remarks
This is normally called from controller before returning view action result. For self-hosted web servers, route ID is passed as a command line parameter, e.g.: myview.cshtml?RouteID=ShowDeleted

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_ConfigureView">ConfigureView Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />
# WebPageController.GetPage Method (String, CancellationToken)
 

Common page request handler.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/dn433929" target="_blank">RouteAttribute</a>("{pageName}")]
[<a href="http://msdn2.microsoft.com/en-us/library/hh834620" target="_blank">HttpGetAttribute</a>]
public <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a><<a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a>> GetPage(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> pageName,
	<a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> cancellationToken
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/dn433929" target="_blank">RouteAttribute</a>("{pageName}")>
<<a href="http://msdn2.microsoft.com/en-us/library/hh834620" target="_blank">HttpGetAttribute</a>>
Public Function GetPage ( 
	pageName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	cancellationToken As <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a>)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/dn433929" target="_blank">RouteAttribute</a>(L"{pageName}")]
[<a href="http://msdn2.microsoft.com/en-us/library/hh834620" target="_blank">HttpGetAttribute</a>]
<a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a><<a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a>^>^ GetPage(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ pageName, 
	<a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> cancellationToken
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/dn433929" target="_blank">RouteAttribute</a>("{pageName}")>]
[<<a href="http://msdn2.microsoft.com/en-us/library/hh834620" target="_blank">HttpGetAttribute</a>>]
member GetPage : 
        pageName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        cancellationToken : <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> -> <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a><<a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a>> 

```

**JavaScript**<br />
``` JavaScript
function GetPage(pageName, cancellationToken);
```


#### Parameters
&nbsp;<dl><dt>pageName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Page name to render.</dd><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />Propagates notification from client that operations should be canceled.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a>)<br />Rendered page result for given page.

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_WebPageController">WebPageController Class</a><br /><a href="Overload_GSF_Web_Hosting_WebPageController_GetPage">GetPage Overload</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br />
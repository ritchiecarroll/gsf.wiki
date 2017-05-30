# AuthorizeControllerRoleAttribute.OnException Method 
 

Called when an exception occurs.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void OnException(
	<a href="http://msdn2.microsoft.com/en-us/library/dd505212" target="_blank">ExceptionContext</a> filterContext
)
```

**VB**<br />
``` VB
Public Sub OnException ( 
	filterContext As <a href="http://msdn2.microsoft.com/en-us/library/dd505212" target="_blank">ExceptionContext</a>
)
```

**C++**<br />
``` C++
public:
virtual void OnException(
	<a href="http://msdn2.microsoft.com/en-us/library/dd505212" target="_blank">ExceptionContext</a>^ filterContext
) sealed
```

**F#**<br />
``` F#
abstract OnException : 
        filterContext : <a href="http://msdn2.microsoft.com/en-us/library/dd505212" target="_blank">ExceptionContext</a> -> unit 
override OnException : 
        filterContext : <a href="http://msdn2.microsoft.com/en-us/library/dd505212" target="_blank">ExceptionContext</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnException(filterContext);
```


#### Parameters
&nbsp;<dl><dt>filterContext</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd505212" target="_blank">ExceptionContext</a><br />The filter context.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/dd492895" target="_blank">IExceptionFilter.OnException(ExceptionContext)</a><br />

## See Also


#### Reference
<a href="T_GSF_Web_Security_AuthorizeControllerRoleAttribute">AuthorizeControllerRoleAttribute Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />
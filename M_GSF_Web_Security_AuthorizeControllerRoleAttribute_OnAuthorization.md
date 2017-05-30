# AuthorizeControllerRoleAttribute.OnAuthorization Method 
 

Called when authorization is required.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void OnAuthorization(
	<a href="http://msdn2.microsoft.com/en-us/library/dd460506" target="_blank">AuthorizationContext</a> filterContext
)
```

**VB**<br />
``` VB
Public Sub OnAuthorization ( 
	filterContext As <a href="http://msdn2.microsoft.com/en-us/library/dd460506" target="_blank">AuthorizationContext</a>
)
```

**C++**<br />
``` C++
public:
virtual void OnAuthorization(
	<a href="http://msdn2.microsoft.com/en-us/library/dd460506" target="_blank">AuthorizationContext</a>^ filterContext
) sealed
```

**F#**<br />
``` F#
abstract OnAuthorization : 
        filterContext : <a href="http://msdn2.microsoft.com/en-us/library/dd460506" target="_blank">AuthorizationContext</a> -> unit 
override OnAuthorization : 
        filterContext : <a href="http://msdn2.microsoft.com/en-us/library/dd460506" target="_blank">AuthorizationContext</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnAuthorization(filterContext);
```


#### Parameters
&nbsp;<dl><dt>filterContext</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd460506" target="_blank">AuthorizationContext</a><br />The filter context.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/dd492255" target="_blank">IAuthorizationFilter.OnAuthorization(AuthorizationContext)</a><br />

## See Also


#### Reference
<a href="T_GSF_Web_Security_AuthorizeControllerRoleAttribute">AuthorizeControllerRoleAttribute Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />
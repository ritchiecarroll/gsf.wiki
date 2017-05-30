# SecurityPrincipal Constructor 
 

Initializes a new instance of the <a href="T_GSF_Security_SecurityPrincipal">SecurityPrincipal</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SecurityPrincipal(
	<a href="T_GSF_Security_SecurityIdentity">SecurityIdentity</a> identity
)
```

**VB**<br />
``` VB
Public Sub New ( 
	identity As <a href="T_GSF_Security_SecurityIdentity">SecurityIdentity</a>
)
```

**C++**<br />
``` C++
public:
SecurityPrincipal(
	<a href="T_GSF_Security_SecurityIdentity">SecurityIdentity</a>^ identity
)
```

**F#**<br />
``` F#
new : 
        identity : <a href="T_GSF_Security_SecurityIdentity">SecurityIdentity</a> -> SecurityPrincipal
```

**JavaScript**<br />
``` JavaScript
GSF.Security.SecurityPrincipal = function(identity);
```


#### Parameters
&nbsp;<dl><dt>identity</dt><dd>Type: <a href="T_GSF_Security_SecurityIdentity">GSF.Security.SecurityIdentity</a><br />An <a href="T_GSF_Security_SecurityIdentity">SecurityIdentity</a> object.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Value specified for *identity* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Security_SecurityPrincipal">SecurityPrincipal Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />
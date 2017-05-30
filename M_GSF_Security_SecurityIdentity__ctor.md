# SecurityIdentity Constructor 
 

Initializes a new instance of the <a href="T_GSF_Security_SecurityIdentity">SecurityIdentity</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SecurityIdentity(
	<a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> provider
)
```

**VB**<br />
``` VB
Public Sub New ( 
	provider As <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>
)
```

**C++**<br />
``` C++
public:
SecurityIdentity(
	<a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>^ provider
)
```

**F#**<br />
``` F#
new : 
        provider : <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> -> SecurityIdentity
```

**JavaScript**<br />
``` JavaScript
GSF.Security.SecurityIdentity = function(provider);
```


#### Parameters
&nbsp;<dl><dt>provider</dt><dd>Type: <a href="T_GSF_Security_ISecurityProvider">GSF.Security.ISecurityProvider</a><br />An <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> of the user.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Value specified for *provider* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Security_SecurityIdentity">SecurityIdentity Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />
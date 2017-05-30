# SecurityPrincipal.IsInRole Method 
 

Determines whether the user is a member of either of the specified *roles*.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsInRole(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> roles
)
```

**VB**<br />
``` VB
Public Function IsInRole ( 
	roles As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsInRole(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ roles
) sealed
```

**F#**<br />
``` F#
abstract IsInRole : 
        roles : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override IsInRole : 
        roles : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function IsInRole(roles);
```


#### Parameters
&nbsp;<dl><dt>roles</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Comma separated list of roles to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the user is a member of either of the specified *roles*, otherwise false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/3cdewxwy" target="_blank">IPrincipal.IsInRole(String)</a><br />

## See Also


#### Reference
<a href="T_GSF_Security_SecurityPrincipal">SecurityPrincipal Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />
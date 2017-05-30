# UserRoleCache.SaveUserRole Method 
 

Serializes the *roles* for the given *userName* into the <a href="T_GSF_Security_UserRoleCache">UserRoleCache</a>.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SaveUserRole(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> userName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] roles
)
```

**VB**<br />
``` VB
Public Sub SaveUserRole ( 
	userName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	roles As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
)
```

**C++**<br />
``` C++
public:
void SaveUserRole(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ userName, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ roles
)
```

**F#**<br />
``` F#
member SaveUserRole : 
        userName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        roles : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
function SaveUserRole(userName, roles);
```


#### Parameters
&nbsp;<dl><dt>userName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />User name associated with access role to retrieve.</dd><dt>roles</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Access roles to update or populate.</dd></dl>

## Remarks

This will add an entry into the user roles cache for *userName* if it doesn't exist; otherwise existing entry will be updated.

Updates are automatically queued up for serialization so user does not need to call <a href="M_GSF_Security_UserRoleCache_Save">Save()</a>.


## See Also


#### Reference
<a href="T_GSF_Security_UserRoleCache">UserRoleCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />
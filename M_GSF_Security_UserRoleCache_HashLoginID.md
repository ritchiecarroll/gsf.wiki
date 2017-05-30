# UserRoleCache.HashLoginID Method 
 

Calculates the hash of the *userName* used as the key for the user roles dictionary.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> HashLoginID(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> userName
)
```

**VB**<br />
``` VB
Protected Function HashLoginID ( 
	userName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
protected:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ HashLoginID(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ userName
)
```

**F#**<br />
``` F#
member HashLoginID : 
        userName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function HashLoginID(userName);
```


#### Parameters
&nbsp;<dl><dt>userName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />User name to hash.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The Base64 encoded calculated SHA-2 hash of the *userName* used as the key for the user roles dictionary.

## Remarks
For added security, a hash of the *userName* is used as the key for accessing roles in the user roles cache instead of the actual *userName*. This method allows the consumer to properly calculate this hash when directly using the user data cache.

## See Also


#### Reference
<a href="T_GSF_Security_UserRoleCache">UserRoleCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />
# UserDataCache.HashLoginID Method 
 

Calculates the hash of the *loginID* used as the key for the user data cache.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> HashLoginID(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> loginID
)
```

**VB**<br />
``` VB
Protected Function HashLoginID ( 
	loginID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
protected:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ HashLoginID(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ loginID
)
```

**F#**<br />
``` F#
member HashLoginID : 
        loginID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function HashLoginID(loginID);
```


#### Parameters
&nbsp;<dl><dt>loginID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Login ID to hash.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The Base64 encoded calculated SHA-2 hash of the *loginID* used as the key for the user data cache.

## Remarks
For added security, a hash of the *loginID* is used as the key for <a href="T_GSF_Security_UserData">UserData</a> in the user data cache instead of the actual *loginID*. This method allows the consumer to properly calculate this hash when directly using the user data cache.

## See Also


#### Reference
<a href="T_GSF_Security_UserDataCache">UserDataCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />
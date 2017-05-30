# Cipher.GetPasswordHash Method 
 

Gets the Base64 encoded SHA-256 hash of given user password.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetPasswordHash(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> password,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> categoryID = 0
)
```

**VB**<br />
``` VB
Public Shared Function GetPasswordHash ( 
	password As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional categoryID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 0
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetPasswordHash(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ password, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> categoryID = 0
)
```

**F#**<br />
``` F#
static member GetPasswordHash : 
        password : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?categoryID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _categoryID = defaultArg categoryID 0
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Cipher.GetPasswordHash = function(password, categoryID);
```


#### Parameters
&nbsp;<dl><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />User password to get hash for.</dd><dt>categoryID (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Specifies the desired category ID.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Base64 encoded SHA-256 hash of user password.

## Remarks
The optional *categoryID* will be appended to the *password* to allow the same password to be used in different contexts and return different results, when useful.

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Cipher">Cipher Class</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />
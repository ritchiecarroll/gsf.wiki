# Cipher.ExportKeyIV Method 
 

Exports a key and initialization vector from the local system key cache.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ExportKeyIV(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> password,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> keySize
)
```

**VB**<br />
``` VB
Public Shared Function ExportKeyIV ( 
	password As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	keySize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ExportKeyIV(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ password, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> keySize
)
```

**F#**<br />
``` F#
static member ExportKeyIV : 
        password : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        keySize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Cipher.ExportKeyIV = function(password, keySize);
```


#### Parameters
&nbsp;<dl><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />User password used for key lookup.</dd><dt>keySize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Specifies the desired key size.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Text based key and initialization vector exported from local key cache.

## Remarks
This method is used to manually export a key to be installed on another computer.

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Cipher">Cipher Class</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />
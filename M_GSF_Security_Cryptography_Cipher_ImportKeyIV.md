# Cipher.ImportKeyIV Method 
 

Imports a key and initialization vector into the local system key cache.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void ImportKeyIV(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> password,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> keySize,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> keyIVText
)
```

**VB**<br />
``` VB
Public Shared Sub ImportKeyIV ( 
	password As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	keySize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	keyIVText As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
static void ImportKeyIV(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ password, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> keySize, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ keyIVText
)
```

**F#**<br />
``` F#
static member ImportKeyIV : 
        password : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        keySize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        keyIVText : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Cipher.ImportKeyIV = function(password, keySize, keyIVText);
```


#### Parameters
&nbsp;<dl><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />User password used for key lookups.</dd><dt>keySize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Specifies the desired key size.</dd><dt>keyIVText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Text based key and initialization vector to import into local key cache.</dd></dl>

## Remarks
This method is used to manually import a key created on another computer.

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Cipher">Cipher Class</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />
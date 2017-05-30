# PasswordGenerator.GeneratePassword Method (Int32, Int32)
 

Generates a password with length between the given *minLength* and *maxLength*.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GeneratePassword(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> minLength,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maxLength
)
```

**VB**<br />
``` VB
Public Function GeneratePassword ( 
	minLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	maxLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GeneratePassword(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> minLength, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maxLength
)
```

**F#**<br />
``` F#
member GeneratePassword : 
        minLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        maxLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function GeneratePassword(minLength, maxLength);
```


#### Parameters
&nbsp;<dl><dt>minLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The minimum length of the generated password.</dd><dt>maxLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum length of the generated password.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A randomly generated password.

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_PasswordGenerator">PasswordGenerator Class</a><br /><a href="Overload_GSF_Security_Cryptography_PasswordGenerator_GeneratePassword">GeneratePassword Overload</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />
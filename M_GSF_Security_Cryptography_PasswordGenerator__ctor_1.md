# PasswordGenerator Constructor (IEnumerable(CharacterGroup))
 

Creates a new instance of the <a href="T_GSF_Security_Cryptography_PasswordGenerator">PasswordGenerator</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public PasswordGenerator(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Security_Cryptography_CharacterGroup">CharacterGroup</a>> characterGroups
)
```

**VB**<br />
``` VB
Public Sub New ( 
	characterGroups As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Security_Cryptography_CharacterGroup">CharacterGroup</a>)
)
```

**C++**<br />
``` C++
public:
PasswordGenerator(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Security_Cryptography_CharacterGroup">CharacterGroup</a>^>^ characterGroups
)
```

**F#**<br />
``` F#
new : 
        characterGroups : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Security_Cryptography_CharacterGroup">CharacterGroup</a>> -> PasswordGenerator
```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.PasswordGenerator = function(characterGroups);
```


#### Parameters
&nbsp;<dl><dt>characterGroups</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Security_Cryptography_CharacterGroup">CharacterGroup</a>)<br />The list of character groups used to generate passwords.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_PasswordGenerator">PasswordGenerator Class</a><br /><a href="Overload_GSF_Security_Cryptography_PasswordGenerator__ctor">PasswordGenerator Overload</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />
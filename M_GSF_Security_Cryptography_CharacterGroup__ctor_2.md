# CharacterGroup Constructor (String, Int32)
 

Creates a new instance of the <a href="T_GSF_Security_Cryptography_CharacterGroup">CharacterGroup</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CharacterGroup(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> characters,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> minOccurrence
)
```

**VB**<br />
``` VB
Public Sub New ( 
	characters As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	minOccurrence As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
CharacterGroup(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ characters, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> minOccurrence
)
```

**F#**<br />
``` F#
new : 
        characters : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        minOccurrence : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> CharacterGroup
```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.CharacterGroup = function(characters, minOccurrence);
```


#### Parameters
&nbsp;<dl><dt>characters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String representing the characters in the character group.</dd><dt>minOccurrence</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The minimum number of occurrences of this character group in the password.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_CharacterGroup">CharacterGroup Class</a><br /><a href="Overload_GSF_Security_Cryptography_CharacterGroup__ctor">CharacterGroup Overload</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />
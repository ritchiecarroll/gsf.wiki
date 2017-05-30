# WindowsIniFile.GetSectionKeys Method 
 

Gets an array of keys from the specified section in the INI file.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] GetSectionKeys(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> section
)
```

**VB**<br />
``` VB
Public Function GetSectionKeys ( 
	section As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
```

**C++**<br />
``` C++
public:
virtual array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ GetSectionKeys(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ section
) sealed
```

**F#**<br />
``` F#
abstract GetSectionKeys : 
        section : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] 
override GetSectionKeys : 
        section : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] 
```

**JavaScript**<br />
``` JavaScript
function GetSectionKeys(section);
```


#### Parameters
&nbsp;<dl><dt>section</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Section to retrieve keys from.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />Array of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> keys from the specified section of the INI file.

#### Implements
<a href="M_GSF_Interop_IIniFile_GetSectionKeys">IIniFile.GetSectionKeys(String)</a><br />

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsIniFile">WindowsIniFile Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />
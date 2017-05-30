# FilePath.GetValidFilePath Method 
 

Gets a valid file path by replacing invalid file or directory name characters with *replaceWithCharacter*.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetValidFilePath(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> filePath,
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> replaceWithCharacter = '_'
)
```

**VB**<br />
``` VB
Public Shared Function GetValidFilePath ( 
	filePath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional replaceWithCharacter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a> = "_"C
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetValidFilePath(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ filePath, 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> replaceWithCharacter = L'_'
)
```

**F#**<br />
``` F#
static member GetValidFilePath : 
        filePath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?replaceWithCharacter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> 
(* Defaults:
        let _replaceWithCharacter = defaultArg replaceWithCharacter '_'
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.FilePath.GetValidFilePath = function(filePath, replaceWithCharacter);
```


#### Parameters
&nbsp;<dl><dt>filePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />File path to validate.</dd><dt>replaceWithCharacter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Character to replace invalid file or directory name characters with. Set to '\0' to remove invalid file or directory name characters.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A valid file path with no invalid file or directory name characters.

## See Also


#### Reference
<a href="T_GSF_IO_FilePath">FilePath Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />
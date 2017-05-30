# FilePath.GetValidFileName Method 
 

Gets a valid file name by replacing invalid file name characters with *replaceWithCharacter*.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetValidFileName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fileName,
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> replaceWithCharacter = '_'
)
```

**VB**<br />
``` VB
Public Shared Function GetValidFileName ( 
	fileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional replaceWithCharacter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a> = "_"C
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetValidFileName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fileName, 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> replaceWithCharacter = L'_'
)
```

**F#**<br />
``` F#
static member GetValidFileName : 
        fileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?replaceWithCharacter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> 
(* Defaults:
        let _replaceWithCharacter = defaultArg replaceWithCharacter '_'
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.FilePath.GetValidFileName = function(fileName, replaceWithCharacter);
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />File name to validate.</dd><dt>replaceWithCharacter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Character to replace invalid file name characters with. Set to '\0' to remove invalid file name characters.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A valid file name with no invalid file name characters.

## Remarks
This function expects a file name, not a file name with a path. To properly get a valid file path, where all directory names and the file name are validated, use the <a href="M_GSF_IO_FilePath_GetValidFilePath">GetValidFilePath(String, Char)</a>. Calling the GetValidFileName(String, Char) function will a full path will yield all directory separators replaced with the *replaceWithCharacter*.

## See Also


#### Reference
<a href="T_GSF_IO_FilePath">FilePath Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />
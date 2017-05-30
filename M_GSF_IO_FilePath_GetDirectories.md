# FilePath.GetDirectories Method 
 

Returns the names of the subdirectories (including their paths) that match the specified search pattern in the specified directory, and optionally searches subdirectories.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] GetDirectories(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> path,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> searchPattern = "*",
	<a href="http://msdn2.microsoft.com/en-us/library/ms143448" target="_blank">SearchOption</a> searchOption = <a href="http://msdn2.microsoft.com/en-us/library/ms143448" target="_blank">SearchOption</a>.AllDirectories,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionHandler = null
)
```

**VB**<br />
``` VB
Public Shared Function GetDirectories ( 
	path As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional searchPattern As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "*",
	Optional searchOption As <a href="http://msdn2.microsoft.com/en-us/library/ms143448" target="_blank">SearchOption</a> = <a href="http://msdn2.microsoft.com/en-us/library/ms143448" target="_blank">SearchOption</a>.AllDirectories,
	Optional exceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>) = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ GetDirectories(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ path, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ searchPattern = L"*", 
	<a href="http://msdn2.microsoft.com/en-us/library/ms143448" target="_blank">SearchOption</a> searchOption = <a href="http://msdn2.microsoft.com/en-us/library/ms143448" target="_blank">SearchOption</a>::AllDirectories, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionHandler = nullptr
)
```

**F#**<br />
``` F#
static member GetDirectories : 
        path : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?searchPattern : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?searchOption : <a href="http://msdn2.microsoft.com/en-us/library/ms143448" target="_blank">SearchOption</a> * 
        ?exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> 
(* Defaults:
        let _searchPattern = defaultArg searchPattern "*"
        let _searchOption = defaultArg searchOption <a href="http://msdn2.microsoft.com/en-us/library/ms143448" target="_blank">SearchOption</a>.AllDirectories
        let _exceptionHandler = defaultArg exceptionHandler null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.FilePath.GetDirectories = function(path, searchPattern, searchOption, exceptionHandler);
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The relative or absolute path to the directory to search. This string is not case-sensitive.</dd><dt>searchPattern (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The search string to match against the names of subdirectories in *path*. This parameter can contain a combination of valid literal and wildcard characters, but doesn't support regular expressions.</dd><dt>searchOption (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms143448" target="_blank">System.IO.SearchOption</a><br />One of the enumeration values that specifies whether the search operation should include all subdirectories or only the current directory.</dd><dt>exceptionHandler (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Handles exceptions thrown during directory enumeration.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />An array of the full names (including paths) of the subdirectories that match the specified criteria, or an empty array if no directories are found.

## See Also


#### Reference
<a href="T_GSF_IO_FilePath">FilePath Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />
# FilePath.IsFilePatternMatch Method (String[], String, Boolean)
 

Determines whether the specified file name matches any of the given file specs (wildcards are defined as '*' or '?' characters).

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsFilePatternMatch(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] fileSpecs,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> filePath,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ignoreCase
)
```

**VB**<br />
``` VB
Public Shared Function IsFilePatternMatch ( 
	fileSpecs As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>(),
	filePath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ignoreCase As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsFilePatternMatch(
	array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ fileSpecs, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ filePath, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ignoreCase
)
```

**F#**<br />
``` F#
static member IsFilePatternMatch : 
        fileSpecs : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] * 
        filePath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ignoreCase : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.FilePath.IsFilePatternMatch = function(fileSpecs, filePath, ignoreCase);
```


#### Parameters
&nbsp;<dl><dt>fileSpecs</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />The file specs used for matching the specified file name.</dd><dt>filePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The file path to be tested against the specified file specs for a match.</dd><dt>ignoreCase</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` to specify a case-insensitive match; otherwise `false`.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the specified file name matches any of the given file specs; otherwise `false`.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*filePath* contains one or more of the invalid characters defined in <a href="http://msdn2.microsoft.com/en-us/library/ms143439" target="_blank">GetInvalidPathChars()</a>.</td></tr></table>

## Remarks
The syntax for *fileSpecs* adheres to the following rules: <ul><li>Either '\' or '/' (as defined by <a href="http://msdn2.microsoft.com/en-us/library/12hzbdxy" target="_blank">DirectorySeparatorChar</a> and <a href="http://msdn2.microsoft.com/en-us/library/ytkx7x94" target="_blank">AltDirectorySeparatorChar</a>) can match the other.</li><li>A single '\' or '/' at the beginning of the pattern matches any valid path root (such as "C:\" or "\\server\share").</li><li>A '?' matches a single character which would be valid in a file name (as defined by <a href="http://msdn2.microsoft.com/en-us/library/ms143438" target="_blank">GetInvalidFileNameChars()</a>).</li><li>A '*' matches any number of characters which would be valid in a file name.</li><li>A sequence of "**\" or "**/" matches any number of sequential directories.</li><li>Any other character matches itself.</li></ul>

## See Also


#### Reference
<a href="T_GSF_IO_FilePath">FilePath Class</a><br /><a href="Overload_GSF_IO_FilePath_IsFilePatternMatch">IsFilePatternMatch Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />
# LogFileCompactor.Compact Method 
 

Reads all log messages from the supplied file.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Compact(
	<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> inputFileNames,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> outputFileName
)
```

**VB**<br />
``` VB
Public Shared Sub Compact ( 
	inputFileNames As <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>),
	outputFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
static void Compact(
	<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ inputFileNames, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ outputFileName
)
```

**F#**<br />
``` F#
static member Compact : 
        inputFileNames : <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> * 
        outputFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.LogFileCompactor.Compact = function(inputFileNames, outputFileName);
```


#### Parameters
&nbsp;<dl><dt>inputFileNames</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">System.Collections.Generic.ICollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />\[Missing <param name="inputFileNames"/> documentation for "M:GSF.Diagnostics.LogFileCompactor.Compact(System.Collections.Generic.ICollection{System.String},System.String)"\]</dd><dt>outputFileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="outputFileName"/> documentation for "M:GSF.Diagnostics.LogFileCompactor.Compact(System.Collections.Generic.ICollection{System.String},System.String)"\]</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogFileCompactor">LogFileCompactor Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />
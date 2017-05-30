# FileHelper.WriteToFile Method (String, String)
 

Writes the specified *text* to the specified *files*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void WriteToFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> files,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> text
)
```

**VB**<br />
``` VB
Public Shared Sub WriteToFile ( 
	files As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	text As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
static void WriteToFile(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ files, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ text
)
```

**F#**<br />
``` F#
static member WriteToFile : 
        files : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        text : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Exporters.FileHelper.WriteToFile = function(files, text);
```


#### Parameters
&nbsp;<dl><dt>files</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Comma or semi-colon delimitted list of file names to which the *text* is to be written.</dd><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Text to be written to the *files*.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_FileHelper">FileHelper Class</a><br /><a href="Overload_GSF_Historian_Exporters_FileHelper_WriteToFile">WriteToFile Overload</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />
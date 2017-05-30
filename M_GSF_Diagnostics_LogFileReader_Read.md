# LogFileReader.Read Method 
 

Reads all log messages from the supplied file.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>> Read(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> logFileName
)
```

**VB**<br />
``` VB
Public Shared Function Read ( 
	logFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>)
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>^>^ Read(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ logFileName
)
```

**F#**<br />
``` F#
static member Read : 
        logFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>> 

```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.LogFileReader.Read = function(logFileName);
```


#### Parameters
&nbsp;<dl><dt>logFileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="logFileName"/> documentation for "M:GSF.Diagnostics.LogFileReader.Read(System.String)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(<a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>)<br />\[Missing <returns> documentation for "M:GSF.Diagnostics.LogFileReader.Read(System.String)"\]

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogFileReader">LogFileReader Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />
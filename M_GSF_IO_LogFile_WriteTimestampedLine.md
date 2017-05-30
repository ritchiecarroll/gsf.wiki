# LogFile.WriteTimestampedLine Method 
 

Queues the text for writing to the log file.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void WriteTimestampedLine(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> text
)
```

**VB**<br />
``` VB
Public Sub WriteTimestampedLine ( 
	text As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
void WriteTimestampedLine(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ text
)
```

**F#**<br />
``` F#
member WriteTimestampedLine : 
        text : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function WriteTimestampedLine(text);
```


#### Parameters
&nbsp;<dl><dt>text</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text to be written to the log file.</dd></dl>

## Remarks
In addition to the specified text, a timestamp will be prepended, and a "newline" character will appended to the text.

## See Also


#### Reference
<a href="T_GSF_IO_LogFile">LogFile Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />
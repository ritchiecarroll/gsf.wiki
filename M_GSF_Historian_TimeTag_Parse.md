# TimeTag.Parse Method 
 

Converts the specified string representation of a date and time to its <a href="T_GSF_Historian_TimeTag">TimeTag</a> equivalent.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Historian_TimeTag">TimeTag</a> Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> timetag
)
```

**VB**<br />
``` VB
Public Shared Function Parse ( 
	timetag As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Historian_TimeTag">TimeTag</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Historian_TimeTag">TimeTag</a>^ Parse(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ timetag
)
```

**F#**<br />
``` F#
static member Parse : 
        timetag : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Historian_TimeTag">TimeTag</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Historian.TimeTag.Parse = function(timetag);
```


#### Parameters
&nbsp;<dl><dt>timetag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A string containing the date and time to convert.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Historian_TimeTag">TimeTag</a><br />A <a href="T_GSF_Historian_TimeTag">TimeTag</a> object.

## Remarks
*timetag* can be specified in one of the following format:
&nbsp;<table><tr><th>Time Format</th><th>Format Description</th></tr><tr><td>12-30-2000 23:59:59</td><td>Absolute date and time.</td></tr><tr><td>*</td><td>Evaluates to <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-20s</td><td>Evaluates to 20 seconds before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-10m</td><td>Evaluates to 10 minutes before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-1h</td><td>Evaluates to 1 hour before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr><tr><td>*-1d</td><td>Evaluates to 1 day before <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_TimeTag">TimeTag Class</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />
# StateRecordDataPoint.TimeZoneIndex Property 
 

Gets or sets the 0-based index of the time-zone for the <a href="P_GSF_Historian_Files_StateRecordDataPoint_Time">Time</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> TimeZoneIndex { get; set; }
```

**VB**<br />
``` VB
Public Property TimeZoneIndex As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> TimeZoneIndex {
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value);
}
```

**F#**<br />
``` F#
member TimeZoneIndex : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_TimeZoneIndex();
function set_TimeZoneIndex(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is not positive or zero.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
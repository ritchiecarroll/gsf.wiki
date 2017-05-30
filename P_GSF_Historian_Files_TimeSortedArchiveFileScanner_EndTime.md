# TimeSortedArchiveFileScanner.EndTime Property 
 

Gets or sets the maximum value of the timestamps of the data points returned by the scanner.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_TimeTag">TimeTag</a> EndTime { get; set; }
```

**VB**<br />
``` VB
Public Property EndTime As <a href="T_GSF_Historian_TimeTag">TimeTag</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Historian_TimeTag">TimeTag</a>^ EndTime {
	<a href="T_GSF_Historian_TimeTag">TimeTag</a>^ get () sealed;
	void set (<a href="T_GSF_Historian_TimeTag">TimeTag</a>^ value) sealed;
}
```

**F#**<br />
``` F#
abstract EndTime : <a href="T_GSF_Historian_TimeTag">TimeTag</a> with get, set
override EndTime : <a href="T_GSF_Historian_TimeTag">TimeTag</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_EndTime();
function set_EndTime(value);
```


#### Property Value
Type: <a href="T_GSF_Historian_TimeTag">TimeTag</a>

#### Implements
<a href="P_GSF_Historian_Files_IArchiveFileScanner_EndTime">IArchiveFileScanner.EndTime</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_Files_TimeSortedArchiveFileScanner">TimeSortedArchiveFileScanner Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
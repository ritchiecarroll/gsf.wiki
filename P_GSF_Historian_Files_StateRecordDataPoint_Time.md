# StateRecordDataPoint.Time Property 
 

Gets or sets the <a href="T_GSF_Historian_TimeTag">TimeTag</a> of <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="T_GSF_Historian_TimeTag">TimeTag</a> Time { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property Time As <a href="T_GSF_Historian_TimeTag">TimeTag</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Historian_TimeTag">TimeTag</a>^ Time {
	<a href="T_GSF_Historian_TimeTag">TimeTag</a>^ get () override;
	void set (<a href="T_GSF_Historian_TimeTag">TimeTag</a>^ value) override;
}
```

**F#**<br />
``` F#
abstract Time : <a href="T_GSF_Historian_TimeTag">TimeTag</a> with get, set
override Time : <a href="T_GSF_Historian_TimeTag">TimeTag</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Time();
function set_Time(value);
```


#### Property Value
Type: <a href="T_GSF_Historian_TimeTag">TimeTag</a>

#### Implements
<a href="P_GSF_Historian_IDataPoint_Time">IDataPoint.Time</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is not between 01/01/1995 and 01/19/2063.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
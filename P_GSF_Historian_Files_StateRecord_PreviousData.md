# StateRecord.PreviousData Property 
 

Gets or sets the previous <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a> received for the <a href="P_GSF_Historian_Files_StateRecord_HistorianID">HistorianID</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a> PreviousData { get; set; }
```

**VB**<br />
``` VB
Public Property PreviousData As <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a>^ PreviousData {
	<a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a>^ get ();
	void set (<a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a>^ value);
}
```

**F#**<br />
``` F#
member PreviousData : <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_PreviousData();
function set_PreviousData(value);
```


#### Property Value
Type: <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The value being assigned is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_StateRecord">StateRecord Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
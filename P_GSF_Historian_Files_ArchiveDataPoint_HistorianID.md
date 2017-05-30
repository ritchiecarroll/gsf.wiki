# ArchiveDataPoint.HistorianID Property 
 

Gets or sets the historian identifier of <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> HistorianID { get; set; }
```

**VB**<br />
``` VB
Public Property HistorianID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> HistorianID {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract HistorianID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
override HistorianID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_HistorianID();
function set_HistorianID(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_Historian_IDataPoint_HistorianID">IDataPoint.HistorianID</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is not positive or -1.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
# MetadataRecord.SourceID Property 
 

Gets or sets the numeric identifier of the data source for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> SourceID { get; set; }
```

**VB**<br />
``` VB
Public Property SourceID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> SourceID {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member SourceID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_SourceID();
function set_SourceID(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is not positive or zero.</td></tr></table>

## Remarks
SourceID is used for the determination of "global time" when that client option is in effect. When "global time" is in effect, the historian returns the current data time for a <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a> based on the latest time received for all <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>s with the same SourceID.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
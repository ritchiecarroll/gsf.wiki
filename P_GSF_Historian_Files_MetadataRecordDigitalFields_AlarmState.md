# MetadataRecordDigitalFields.AlarmState Property 
 

Gets or sets the value (0 or 1) that indicates alarm state for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> AlarmState { get; set; }
```

**VB**<br />
``` VB
Public Property AlarmState As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> AlarmState {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member AlarmState : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_AlarmState();
function set_AlarmState(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is not -1, 0 or 1.</td></tr></table>

## Remarks
A value of -1 indicates no alarm state.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataRecordDigitalFields">MetadataRecordDigitalFields Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
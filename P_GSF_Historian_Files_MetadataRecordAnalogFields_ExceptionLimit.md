# MetadataRecordAnalogFields.ExceptionLimit Property 
 

Gets or sets the amount, expressed in <a href="P_GSF_Historian_Files_MetadataRecordAnalogFields_EngineeringUnits">EngineeringUnits</a>, by which data values for the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> must change before being sent for archival by the data aquisition source.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> ExceptionLimit { get; set; }
```

**VB**<br />
``` VB
Public Property ExceptionLimit As <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> ExceptionLimit {
	<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> value);
}
```

**F#**<br />
``` F#
member ExceptionLimit : <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float32</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ExceptionLimit();
function set_ExceptionLimit(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataRecordAnalogFields">MetadataRecordAnalogFields Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
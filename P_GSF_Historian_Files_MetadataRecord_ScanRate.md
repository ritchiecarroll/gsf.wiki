# MetadataRecord.ScanRate Property 
 

Gets or sets the rate at which the source device scans and sends data for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> ScanRate { get; set; }
```

**VB**<br />
``` VB
Public Property ScanRate As <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> ScanRate {
	<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> value);
}
```

**F#**<br />
``` F#
member ScanRate : <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float32</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ScanRate();
function set_ScanRate(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>

## Remarks
ScanRate is used by data acquisition components for polling data from the actual device.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
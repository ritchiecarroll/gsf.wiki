# MetadataRecord.CompressionMaxTime Property 
 

Gets or sets the maximum time (in seconds) after which data is to be archived for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompressionMaxTime { get; set; }
```

**VB**<br />
``` VB
Public Property CompressionMaxTime As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompressionMaxTime {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member CompressionMaxTime : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_CompressionMaxTime();
function set_CompressionMaxTime(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
CompressionMaxTime ensures that archived data exist every "n" seconds for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>, which would otherwise be omitted due to compression.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
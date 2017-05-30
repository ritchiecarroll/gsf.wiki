# IArchiveFileScanner.ResumeFrom Property 
 

Gets or sets the data point from which to resume the scan if it was interrupted by a rollover.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="T_GSF_Historian_IDataPoint">IDataPoint</a> ResumeFrom { get; set; }
```

**VB**<br />
``` VB
Property ResumeFrom As <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>
	Get
	Set
```

**C++**<br />
``` C++
property <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^ ResumeFrom {
	<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^ get ();
	void set (<a href="T_GSF_Historian_IDataPoint">IDataPoint</a>^ value);
}
```

**F#**<br />
``` F#
abstract ResumeFrom : <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ResumeFrom();
function set_ResumeFrom(value);
```


#### Property Value
Type: <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_IArchiveFileScanner">IArchiveFileScanner Interface</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
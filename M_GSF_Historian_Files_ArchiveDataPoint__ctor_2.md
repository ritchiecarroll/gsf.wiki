# ArchiveDataPoint Constructor (IMeasurement, Quality)
 

Initializes a new instance of the <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a> class from a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ArchiveDataPoint(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> measurement,
	<a href="T_GSF_Historian_Quality">Quality</a> quality
)
```

**VB**<br />
``` VB
Public Sub New ( 
	measurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>,
	quality As <a href="T_GSF_Historian_Quality">Quality</a>
)
```

**C++**<br />
``` C++
public:
ArchiveDataPoint(
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ measurement, 
	<a href="T_GSF_Historian_Quality">Quality</a> quality
)
```

**F#**<br />
``` F#
new : 
        measurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> * 
        quality : <a href="T_GSF_Historian_Quality">Quality</a> -> ArchiveDataPoint
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.ArchiveDataPoint = function(measurement, quality);
```


#### Parameters
&nbsp;<dl><dt>measurement</dt><dd>Type: <a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a><br />Object that implements the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> interface.</dd><dt>quality</dt><dd>Type: <a href="T_GSF_Historian_Quality">GSF.Historian.Quality</a><br />Specific <a href="P_GSF_Historian_Files_ArchiveDataPoint_Quality">Quality</a> value to apply to new <a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveDataPoint">ArchiveDataPoint Class</a><br /><a href="Overload_GSF_Historian_Files_ArchiveDataPoint__ctor">ArchiveDataPoint Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
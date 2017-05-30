# ExportType Enumeration
 

Indicates the processing frequency of an <a href="T_GSF_Historian_Exporters_Export">Export</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum ExportType
```

**VB**<br />
``` VB
Public Enumeration ExportType
```

**C++**<br />
``` C++
public enum class ExportType
```

**F#**<br />
``` F#
type ExportType
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Exporters.ExportType = function();
GSF.Historian.Exporters.ExportType.createEnum('GSF.Historian.Exporters.ExportType', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Historian.Exporters.ExportType.Manual">**Manual**</td><td>0</td><td><a href="T_GSF_Historian_Exporters_Export">Export</a> is to be processed only when a request is made to process it.</td></tr><tr><td /><td target="F:GSF.Historian.Exporters.ExportType.RealTime">**RealTime**</td><td>1</td><td><a href="T_GSF_Historian_Exporters_Export">Export</a> is to be processed as time-series data is received in real-time.</td></tr><tr><td /><td target="F:GSF.Historian.Exporters.ExportType.Intervaled">**Intervaled**</td><td>2</td><td><a href="T_GSF_Historian_Exporters_Export">Export</a> is to be processed at a set interval regardless of change in the time-series data.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />
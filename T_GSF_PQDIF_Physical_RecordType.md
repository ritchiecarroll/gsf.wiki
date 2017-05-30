# RecordType Enumeration
 

Enumeration that defines type of record as per header definition.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum RecordType
```

**VB**<br />
``` VB
Public Enumeration RecordType
```

**C++**<br />
``` C++
public enum class RecordType
```

**F#**<br />
``` F#
type RecordType
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Physical.RecordType = function();
GSF.PQDIF.Physical.RecordType.createEnum('GSF.PQDIF.Physical.RecordType', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PQDIF.Physical.RecordType.Container">**Container**</td><td>0</td><td>Represents a record level tag which identifies the container record. Always the first one in the file, and only one per file.</td></tr><tr><td /><td target="F:GSF.PQDIF.Physical.RecordType.DataSource">**DataSource**</td><td>1</td><td>Represents a record level tag which identifies the data source record. Instrument level information.</td></tr><tr><td /><td target="F:GSF.PQDIF.Physical.RecordType.MonitorSettings">**MonitorSettings**</td><td>2</td><td>Represents an optional record level tag which identifies configuration parameters. Used to capture configuration changes on the data source.</td></tr><tr><td /><td target="F:GSF.PQDIF.Physical.RecordType.Observation">**Observation**</td><td>3</td><td>Represents a record-level tag which identifies an observation. Used to capture an event, measurements etc.</td></tr><tr><td /><td target="F:GSF.PQDIF.Physical.RecordType.Blank">**Blank**</td><td>4</td><td>Represents a record-level tag which identifies a blank record.</td></tr><tr><td /><td target="F:GSF.PQDIF.Physical.RecordType.Unknown">**Unknown**</td><td>5</td><td>Represents a record-level tag which is unknown to this library.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />
# PhysicalWriter.WriteRecord Method 
 

Writes the given record to the PQDIF file.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void WriteRecord(
	<a href="T_GSF_PQDIF_Physical_Record">Record</a> record,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> lastRecord = false
)
```

**VB**<br />
``` VB
Public Sub WriteRecord ( 
	record As <a href="T_GSF_PQDIF_Physical_Record">Record</a>,
	Optional lastRecord As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
)
```

**C++**<br />
``` C++
public:
void WriteRecord(
	<a href="T_GSF_PQDIF_Physical_Record">Record</a>^ record, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> lastRecord = false
)
```

**F#**<br />
``` F#
member WriteRecord : 
        record : <a href="T_GSF_PQDIF_Physical_Record">Record</a> * 
        ?lastRecord : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _lastRecord = defaultArg lastRecord false
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function WriteRecord(record, lastRecord);
```


#### Parameters
&nbsp;<dl><dt>record</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_Record">GSF.PQDIF.Physical.Record</a><br />The record to be written to the file.</dd><dt>lastRecord (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Indicates whether this record is the last record in the file.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_PhysicalWriter">PhysicalWriter Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />
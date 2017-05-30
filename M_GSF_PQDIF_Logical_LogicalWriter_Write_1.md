# LogicalWriter.Write Method (ObservationRecord, Boolean)
 

Writes the given observation record, as well as its data source and monitor settings records if necessary, to the file stream.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Write(
	<a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a> observationRecord,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> lastRecord = false
)
```

**VB**<br />
``` VB
Public Sub Write ( 
	observationRecord As <a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a>,
	Optional lastRecord As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false
)
```

**C++**<br />
``` C++
public:
void Write(
	<a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a>^ observationRecord, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> lastRecord = false
)
```

**F#**<br />
``` F#
member Write : 
        observationRecord : <a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a> * 
        ?lastRecord : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _lastRecord = defaultArg lastRecord false
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function Write(observationRecord, lastRecord);
```


#### Parameters
&nbsp;<dl><dt>observationRecord</dt><dd>Type: <a href="T_GSF_PQDIF_Logical_ObservationRecord">GSF.PQDIF.Logical.ObservationRecord</a><br />The observation record to be written to the PQDIF file.</dd><dt>lastRecord (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Indicates whether this observation record is the last record in the file.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_LogicalWriter">LogicalWriter Class</a><br /><a href="Overload_GSF_PQDIF_Logical_LogicalWriter_Write">Write Overload</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />
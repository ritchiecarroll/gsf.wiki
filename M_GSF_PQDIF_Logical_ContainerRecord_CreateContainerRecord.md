# ContainerRecord.CreateContainerRecord Method 
 

Creates a new container record from the given physical record if the physical record is of type container. Returns null if it is not.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PQDIF_Logical_ContainerRecord">ContainerRecord</a> CreateContainerRecord(
	<a href="T_GSF_PQDIF_Physical_Record">Record</a> physicalRecord
)
```

**VB**<br />
``` VB
Public Shared Function CreateContainerRecord ( 
	physicalRecord As <a href="T_GSF_PQDIF_Physical_Record">Record</a>
) As <a href="T_GSF_PQDIF_Logical_ContainerRecord">ContainerRecord</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PQDIF_Logical_ContainerRecord">ContainerRecord</a>^ CreateContainerRecord(
	<a href="T_GSF_PQDIF_Physical_Record">Record</a>^ physicalRecord
)
```

**F#**<br />
``` F#
static member CreateContainerRecord : 
        physicalRecord : <a href="T_GSF_PQDIF_Physical_Record">Record</a> -> <a href="T_GSF_PQDIF_Logical_ContainerRecord">ContainerRecord</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.ContainerRecord.CreateContainerRecord = function(physicalRecord);
```


#### Parameters
&nbsp;<dl><dt>physicalRecord</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_Record">GSF.PQDIF.Physical.Record</a><br />The physical record used to create the container record.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PQDIF_Logical_ContainerRecord">ContainerRecord</a><br />The new container record, or null if the physical record does not define a container record.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_ContainerRecord">ContainerRecord Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />
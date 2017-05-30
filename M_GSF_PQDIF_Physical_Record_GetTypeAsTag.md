# Record.GetTypeAsTag Method 
 

Gets the globally unique identifier used to identify the given record type.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> GetTypeAsTag(
	<a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a> recordType
)
```

**VB**<br />
``` VB
Public Shared Function GetTypeAsTag ( 
	recordType As <a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> GetTypeAsTag(
	<a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a> recordType
)
```

**F#**<br />
``` F#
static member GetTypeAsTag : 
        recordType : <a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a> -> <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Physical.Record.GetTypeAsTag = function(recordType);
```


#### Parameters
&nbsp;<dl><dt>recordType</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_RecordType">GSF.PQDIF.Physical.RecordType</a><br />The record type to search for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a><br />The globally unique identifier used to identify the given record type.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_Record">Record Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />
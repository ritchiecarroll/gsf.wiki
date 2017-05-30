# Record.GetRecordType Method 
 

Gets the <a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a> identified by the given tag.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a> GetRecordType(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> recordTypeTag
)
```

**VB**<br />
``` VB
Public Shared Function GetRecordType ( 
	recordTypeTag As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a> GetRecordType(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> recordTypeTag
)
```

**F#**<br />
``` F#
static member GetRecordType : 
        recordTypeTag : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Physical.Record.GetRecordType = function(recordTypeTag);
```


#### Parameters
&nbsp;<dl><dt>recordTypeTag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The tag of the <a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a>.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a><br />The <a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a> identified by the given tag.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_Record">Record Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />
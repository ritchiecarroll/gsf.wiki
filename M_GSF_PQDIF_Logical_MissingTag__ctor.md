# MissingTag Constructor 
 

Creates a new instance of the <a href="T_GSF_PQDIF_Logical_MissingTag">MissingTag</a> class.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public MissingTag(
	<a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a> recordType,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> tagName,
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> tag
)
```

**VB**<br />
``` VB
Public Sub New ( 
	recordType As <a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a>,
	tagName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	tag As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
)
```

**C++**<br />
``` C++
public:
MissingTag(
	<a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a> recordType, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ tagName, 
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> tag
)
```

**F#**<br />
``` F#
new : 
        recordType : <a href="T_GSF_PQDIF_Physical_RecordType">RecordType</a> * 
        tagName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        tag : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> MissingTag
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.MissingTag = function(recordType, tagName, tag);
```


#### Parameters
&nbsp;<dl><dt>recordType</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_RecordType">GSF.PQDIF.Physical.RecordType</a><br />The type of record the tag is missing from.</dd><dt>tagName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the tag.</dd><dt>tag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The globally unique identifier for the tag.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_MissingTag">MissingTag Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />
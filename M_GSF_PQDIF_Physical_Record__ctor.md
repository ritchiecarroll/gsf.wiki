# Record Constructor 
 

Creates an instance of <a href="T_GSF_PQDIF_Physical_Record">Record</a>.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Record(
	<a href="T_GSF_PQDIF_Physical_RecordHeader">RecordHeader</a> header,
	<a href="T_GSF_PQDIF_Physical_RecordBody">RecordBody</a> body
)
```

**VB**<br />
``` VB
Public Sub New ( 
	header As <a href="T_GSF_PQDIF_Physical_RecordHeader">RecordHeader</a>,
	body As <a href="T_GSF_PQDIF_Physical_RecordBody">RecordBody</a>
)
```

**C++**<br />
``` C++
public:
Record(
	<a href="T_GSF_PQDIF_Physical_RecordHeader">RecordHeader</a>^ header, 
	<a href="T_GSF_PQDIF_Physical_RecordBody">RecordBody</a>^ body
)
```

**F#**<br />
``` F#
new : 
        header : <a href="T_GSF_PQDIF_Physical_RecordHeader">RecordHeader</a> * 
        body : <a href="T_GSF_PQDIF_Physical_RecordBody">RecordBody</a> -> Record
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Physical.Record = function(header, body);
```


#### Parameters
&nbsp;<dl><dt>header</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_RecordHeader">GSF.PQDIF.Physical.RecordHeader</a><br />The record header.</dd><dt>body</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_RecordBody">GSF.PQDIF.Physical.RecordBody</a><br />The record body.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_Record">Record Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />
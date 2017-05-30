# PhysicalParser.Seek Method 
 

Jumps in the file to the location of the record with the given header.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Seek(
	<a href="T_GSF_PQDIF_Physical_RecordHeader">RecordHeader</a> header
)
```

**VB**<br />
``` VB
Public Sub Seek ( 
	header As <a href="T_GSF_PQDIF_Physical_RecordHeader">RecordHeader</a>
)
```

**C++**<br />
``` C++
public:
void Seek(
	<a href="T_GSF_PQDIF_Physical_RecordHeader">RecordHeader</a>^ header
)
```

**F#**<br />
``` F#
member Seek : 
        header : <a href="T_GSF_PQDIF_Physical_RecordHeader">RecordHeader</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Seek(header);
```


#### Parameters
&nbsp;<dl><dt>header</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_RecordHeader">GSF.PQDIF.Physical.RecordHeader</a><br />The header to seek to.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_PhysicalParser">PhysicalParser Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />
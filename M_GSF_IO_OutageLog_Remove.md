# OutageLog.Remove Method 
 

Removes the given outage from the outage log.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Remove(
	<a href="T_GSF_IO_Outage">Outage</a> outage
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	outage As <a href="T_GSF_IO_Outage">Outage</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Remove(
	<a href="T_GSF_IO_Outage">Outage</a>^ outage
)
```

**F#**<br />
``` F#
member Remove : 
        outage : <a href="T_GSF_IO_Outage">Outage</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function Remove(outage);
```


#### Parameters
&nbsp;<dl><dt>outage</dt><dd>Type: <a href="T_GSF_IO_Outage">GSF.IO.Outage</a><br />The outage to be removed from the outage log.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the outage was removed; false otherwise.

## See Also


#### Reference
<a href="T_GSF_IO_OutageLog">OutageLog Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />
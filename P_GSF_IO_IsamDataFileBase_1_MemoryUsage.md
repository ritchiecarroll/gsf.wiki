# IsamDataFileBase(*T*).MemoryUsage Property 
 

Gets the approximate memory consumption (in KB) of the file.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> MemoryUsage { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property MemoryUsage As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> MemoryUsage {
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> get ();
}
```

**F#**<br />
``` F#
member MemoryUsage : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_MemoryUsage();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>

## Remarks
MemoryUsage will be zero (0) unless records are loaded in memory.

## See Also


#### Reference
<a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T) Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />
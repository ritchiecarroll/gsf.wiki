# ReusableObjectPool.Clear Method 
 

Releases all the objects currently cached in the specified pool.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Clear(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> type
)
```

**VB**<br />
``` VB
Public Shared Sub Clear ( 
	type As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
)
```

**C++**<br />
``` C++
public:
static void Clear(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ type
)
```

**F#**<br />
``` F#
static member Clear : 
        type : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.ReusableObjectPool.Clear = function(type);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of pool to clear.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ReusableObjectPool">ReusableObjectPool Class</a><br /><a href="N_GSF">GSF Namespace</a><br />
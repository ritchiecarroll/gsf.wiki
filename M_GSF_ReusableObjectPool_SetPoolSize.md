# ReusableObjectPool.SetPoolSize Method 
 

Allocates the pool to the desired *size*.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void SetPoolSize(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> type,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> size
)
```

**VB**<br />
``` VB
Public Shared Sub SetPoolSize ( 
	type As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	size As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
static void SetPoolSize(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ type, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> size
)
```

**F#**<br />
``` F#
static member SetPoolSize : 
        type : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        size : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.ReusableObjectPool.SetPoolSize = function(type, size);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of pool to initialize.</dd><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Desired pool size.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Pool *size* must at least be one.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_ReusableObjectPool">ReusableObjectPool Class</a><br /><a href="N_GSF">GSF Namespace</a><br />
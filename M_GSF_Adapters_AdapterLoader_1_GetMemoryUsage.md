# AdapterLoader(*T*).GetMemoryUsage Method 
 

Gets the memory usage in bytes of the specified *process*.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> GetMemoryUsage(
	<a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a> process
)
```

**VB**<br />
``` VB
Protected Overridable Function GetMemoryUsage ( 
	process As <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> GetMemoryUsage(
	<a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a>^ process
)
```

**F#**<br />
``` F#
abstract GetMemoryUsage : 
        process : <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
override GetMemoryUsage : 
        process : <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
```

**JavaScript**<br />
``` JavaScript
function GetMemoryUsage(process);
```


#### Parameters
&nbsp;<dl><dt>process</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">System.Diagnostics.Process</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a> whose memory usage is to be determined.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Memory usage in bytes of the specified *process*.

## See Also


#### Reference
<a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T) Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />
# CompoundValue(*T*) Constructor (Int32)
 

Creates a new <a href="T_GSF_CompoundValue_1">CompoundValue(T)</a> specifing the total number of composite values to track.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CompoundValue(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**VB**<br />
``` VB
Public Sub New ( 
	count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
CompoundValue(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**F#**<br />
``` F#
new : 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> CompoundValue
```

**JavaScript**<br />
``` JavaScript
GSF.CompoundValue = function(count);
```


#### Parameters
&nbsp;<dl><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total number of composite values to track.</dd></dl>

## Remarks
The specified *count* of items are added to the <a href="T_GSF_CompoundValue_1">CompoundValue(T)</a>, each item will be marked as unassigned (i.e., null).

## See Also


#### Reference
<a href="T_GSF_CompoundValue_1">CompoundValue(T) Class</a><br /><a href="Overload_GSF_CompoundValue_1__ctor">CompoundValue(T) Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />
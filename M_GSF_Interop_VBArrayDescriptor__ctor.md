# VBArrayDescriptor Constructor 
 

Initializes a new instance of the <a href="T_GSF_Interop_VBArrayDescriptor">VBArrayDescriptor</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public VBArrayDescriptor(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>[] arrayLengths,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>[] arrayLowerBounds
)
```

**VB**<br />
``` VB
Public Sub New ( 
	arrayLengths As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>(),
	arrayLowerBounds As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>()
)
```

**C++**<br />
``` C++
public:
VBArrayDescriptor(
	array<<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ arrayLengths, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ arrayLowerBounds
)
```

**F#**<br />
``` F#
new : 
        arrayLengths : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>[] * 
        arrayLowerBounds : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>[] -> VBArrayDescriptor
```

**JavaScript**<br />
``` JavaScript
GSF.Interop.VBArrayDescriptor = function(arrayLengths, arrayLowerBounds);
```


#### Parameters
&nbsp;<dl><dt>arrayLengths</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />Length of array per dimension.</dd><dt>arrayLowerBounds</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a>[]<br />Lower bound of array per dimension.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Interop_VBArrayDescriptor">VBArrayDescriptor Class</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />
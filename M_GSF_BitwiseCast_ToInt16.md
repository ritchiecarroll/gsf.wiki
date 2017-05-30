# BitwiseCast.ToInt16 Method 
 

Performs proper bitwise conversion between unsigned and signed value

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> ToInt16(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> unsignedInt
)
```

**VB**<br />
``` VB
Public Shared Function ToInt16 ( 
	unsignedInt As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> ToInt16(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> unsignedInt
)
```

**F#**<br />
``` F#
static member ToInt16 : 
        unsignedInt : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitwiseCast.ToInt16 = function(unsignedInt);
```


#### Parameters
&nbsp;<dl><dt>unsignedInt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />Unsigned short that is passed in to be converted to a signed short.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a><br />The converted short value.

## Remarks

This function is useful because Convert.ToInt16 will throw an OverflowException for values greater than Int16.MaxValue.

For example, this function correctly converts unsigned 16-bit integer 65535 (i.e., UInt16.MaxValue) to signed 16-bit integer -1.


## See Also


#### Reference
<a href="T_GSF_BitwiseCast">BitwiseCast Class</a><br /><a href="N_GSF">GSF Namespace</a><br />
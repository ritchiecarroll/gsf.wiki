# BitwiseCast.ToUInt16 Method 
 

Performs proper bitwise conversion between signed and unsigned value

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> ToUInt16(
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> signedInt
)
```

**VB**<br />
``` VB
Public Shared Function ToUInt16 ( 
	signedInt As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> ToUInt16(
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> signedInt
)
```

**F#**<br />
``` F#
static member ToUInt16 : 
        signedInt : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.BitwiseCast.ToUInt16 = function(signedInt);
```


#### Parameters
&nbsp;<dl><dt>signedInt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />Signed integer that is passed in to be converted to an unsigned short.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a><br />The unsigned short value.

## Remarks

This function is useful because Convert.ToUInt16 will throw an OverflowException for values less than zero.

For example, this function correctly converts signed 16-bit integer -32768 (i.e., Int16.MinValue) to unsigned 16-bit integer 32768.


## See Also


#### Reference
<a href="T_GSF_BitwiseCast">BitwiseCast Class</a><br /><a href="N_GSF">GSF Namespace</a><br />
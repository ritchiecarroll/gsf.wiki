# ComplexNumber.Pow Method 
 

Returns specified <a href="T_GSF_ComplexNumber">ComplexNumber</a> raised to the specified power.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_ComplexNumber">ComplexNumber</a> Pow(
	<a href="T_GSF_ComplexNumber">ComplexNumber</a> z,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> y
)
```

**VB**<br />
``` VB
Public Shared Function Pow ( 
	z As <a href="T_GSF_ComplexNumber">ComplexNumber</a>,
	y As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="T_GSF_ComplexNumber">ComplexNumber</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_ComplexNumber">ComplexNumber</a> Pow(
	<a href="T_GSF_ComplexNumber">ComplexNumber</a> z, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> y
)
```

**F#**<br />
``` F#
static member Pow : 
        z : <a href="T_GSF_ComplexNumber">ComplexNumber</a> * 
        y : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="T_GSF_ComplexNumber">ComplexNumber</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.ComplexNumber.Pow = function(z, y);
```


#### Parameters
&nbsp;<dl><dt>z</dt><dd>Type: <a href="T_GSF_ComplexNumber">GSF.ComplexNumber</a><br />Complex number to be raised to power *y*.</dd><dt>y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Power to raise <a href="T_GSF_ComplexNumber">ComplexNumber</a>*z*.</dd></dl>

#### Return Value
Type: <a href="T_GSF_ComplexNumber">ComplexNumber</a><br />ComplexNumber representing the result of the operation.

## See Also


#### Reference
<a href="T_GSF_ComplexNumber">ComplexNumber Structure</a><br /><a href="N_GSF">GSF Namespace</a><br />
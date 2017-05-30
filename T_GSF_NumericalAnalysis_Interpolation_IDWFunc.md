# IDWFunc Delegate
 

Function definition for the inverse distance weighting algorithm.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> IDWFunc(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> x,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> y
)
```

**VB**<br />
``` VB
Public Delegate Function IDWFunc ( 
	x As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	y As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public delegate <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> IDWFunc(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> x, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> y
)
```

**F#**<br />
``` F#
type IDWFunc = 
    delegate of 
        x : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        y : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>
```

**JavaScript**<br />
``` JavaScript
function(x, y);
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The x-coordinate of the point at which the value is to be calculated.</dd><dt>y</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The y-coordinate of the point at which the value is to be calculated.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The calculated value at the given location.

## See Also


#### Reference
<a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation Namespace</a><br />
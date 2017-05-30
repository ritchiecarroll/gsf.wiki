# Euclidean.Wrap Method 
 

Wraps a value to a range of values defined by the given minimum value and range.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Wrap(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> minimum,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> range
)
```

**VB**<br />
``` VB
Public Shared Function Wrap ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	minimum As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	range As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Wrap(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> minimum, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> range
)
```

**F#**<br />
``` F#
static member Wrap : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        minimum : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        range : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.NumericalAnalysis.Euclidean.Wrap = function(value, minimum, range);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The value to be wrapped.</dd><dt>minimum</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The minimum value of the range.</dd><dt>range</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The size of the range.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The given value wrapped to the given range.

## Remarks
This method wraps the given value based on the assumption that for every pair of values x and y where x-y=range, the values are equivalent. This is probably most widely understood in terms of angles, where 0, 360, 720, etc. are all equivalent angles. If you wanted to wrap an angle such that it is between 120 and 480, for instance, you could call Euclidean.Wrap(angle, 120, 360).

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_Euclidean">Euclidean Class</a><br /><a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis Namespace</a><br />
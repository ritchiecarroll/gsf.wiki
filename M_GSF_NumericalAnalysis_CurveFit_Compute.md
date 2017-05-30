# CurveFit.Compute Method (Int32, IEnumerable(Point))
 

Computes linear regression over given values.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>[] Compute(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> polynomialOrder,
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/ms602977" target="_blank">Point</a>> values
)
```

**VB**<br />
``` VB
Public Shared Function Compute ( 
	polynomialOrder As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	values As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/ms602977" target="_blank">Point</a>)
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ Compute(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> polynomialOrder, 
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/ms602977" target="_blank">Point</a>>^ values
)
```

**F#**<br />
``` F#
static member Compute : 
        polynomialOrder : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        values : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/ms602977" target="_blank">Point</a>> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.NumericalAnalysis.CurveFit.Compute = function(polynomialOrder, values);
```


#### Parameters
&nbsp;<dl><dt>polynomialOrder</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> for the polynomial order.</dd><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms602977" target="_blank">Point</a>)<br />A list of values.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>[]<br />An array of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> values.

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_CurveFit">CurveFit Class</a><br /><a href="Overload_GSF_NumericalAnalysis_CurveFit_Compute">Compute Overload</a><br /><a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis Namespace</a><br />
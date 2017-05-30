# CurveFit.Compute Method (Int32, IList(Double), IList(Double))
 

Computes linear regression over given values.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>[] Compute(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> polynomialOrder,
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>> xValues,
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>> yValues
)
```

**VB**<br />
``` VB
Public Shared Function Compute ( 
	polynomialOrder As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	xValues As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>),
	yValues As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ Compute(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> polynomialOrder, 
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ xValues, 
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ yValues
)
```

**F#**<br />
``` F#
static member Compute : 
        polynomialOrder : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        xValues : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>> * 
        yValues : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.NumericalAnalysis.CurveFit.Compute = function(polynomialOrder, xValues, yValues);
```


#### Parameters
&nbsp;<dl><dt>polynomialOrder</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> for the polynomial order.</dd><dt>xValues</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />A list of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> x-values.</dd><dt>yValues</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>)<br />A list of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> y-values.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>[]<br />An array of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> values.

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_CurveFit">CurveFit Class</a><br /><a href="Overload_GSF_NumericalAnalysis_CurveFit_Compute">Compute Overload</a><br /><a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis Namespace</a><br />
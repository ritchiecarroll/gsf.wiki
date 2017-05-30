# CurveFit.LeastSquares Method 
 

Uses least squares linear regression to estimate the coefficients a, b, and c from the given (x,y,z) data points for the equation z = a + bx + cy.

**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void LeastSquares(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>[] zValues,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>[] xValues,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>[] yValues,
	out <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> a,
	out <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> b,
	out <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> c
)
```

**VB**<br />
``` VB
Public Shared Sub LeastSquares ( 
	zValues As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>(),
	xValues As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>(),
	yValues As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>(),
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef a As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef b As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef c As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
static void LeastSquares(
	array<<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ zValues, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ xValues, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ yValues, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>% a, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>% b, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>% c
)
```

**F#**<br />
``` F#
static member LeastSquares : 
        zValues : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>[] * 
        xValues : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>[] * 
        yValues : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>[] * 
        a : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> byref * 
        b : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> byref * 
        c : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> byref -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.NumericalAnalysis.CurveFit.LeastSquares = function(zValues, xValues, yValues, a, b, c);
```


#### Parameters
&nbsp;<dl><dt>zValues</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />z-value array</dd><dt>xValues</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />x-value array</dd><dt>yValues</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />y-value array</dd><dt>a</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />the out a coefficient</dd><dt>b</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />the out b coefficient</dd><dt>c</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />the out c coefficient</dd></dl>

## See Also


#### Reference
<a href="T_GSF_NumericalAnalysis_CurveFit">CurveFit Class</a><br /><a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis Namespace</a><br />
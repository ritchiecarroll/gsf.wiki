# CurveFit Class
 

Linear regression algorithm.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.NumericalAnalysis.CurveFit<br />
**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class CurveFit
```

**VB**<br />
``` VB
Public NotInheritable Class CurveFit
```

**C++**<br />
``` C++
public ref class CurveFit abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type CurveFit =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.NumericalAnalysis.CurveFit = function();

Type.createClass(
	'GSF.NumericalAnalysis.CurveFit');
```

The CurveFit type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_NumericalAnalysis_CurveFit_Compute">Compute(Int32, IEnumerable(Point))</a></td><td>
Computes linear regression over given values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_NumericalAnalysis_CurveFit_Compute_1">Compute(Int32, IList(Double), IList(Double))</a></td><td>
Computes linear regression over given values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_NumericalAnalysis_CurveFit_LeastSquares">LeastSquares</a></td><td>
Uses least squares linear regression to estimate the coefficients a, b, and c from the given (x,y,z) data points for the equation z = a + bx + cy.</td></tr></table>&nbsp;
<a href="#curvefit-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_NumericalAnalysis">GSF.NumericalAnalysis Namespace</a><br />
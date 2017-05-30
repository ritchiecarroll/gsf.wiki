# PiecewiseLinearFunction Class
 

Represents a piecewise linear function for calculating values between pivot points.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.NumericalAnalysis.Interpolation.PiecewiseLinearFunction<br />
**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class PiecewiseLinearFunction
```

**VB**<br />
``` VB
Public Class PiecewiseLinearFunction
```

**C++**<br />
``` C++
public ref class PiecewiseLinearFunction
```

**F#**<br />
``` F#
type PiecewiseLinearFunction =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.NumericalAnalysis.Interpolation.PiecewiseLinearFunction = function();

Type.createClass(
	'GSF.NumericalAnalysis.Interpolation.PiecewiseLinearFunction');
```

The PiecewiseLinearFunction type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction__ctor">PiecewiseLinearFunction</a></td><td>
Initializes a new instance of the PiecewiseLinearFunction class</td></tr></table>&nbsp;
<a href="#piecewiselinearfunction-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction_Domain">Domain</a></td><td>
Gets the x-values of the pivot points in the piecewise linear function.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction_Range">Range</a></td><td>
Gets the y-values of the pivot points in the piecewise linear function.</td></tr></table>&nbsp;
<a href="#piecewiselinearfunction-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction_SetDomain">SetDomain</a></td><td>
Sets the x-values of the pivot points in the piecewise linear function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction_SetRange">SetRange</a></td><td>
Sets the y-values of the pivot points in the piecewise linear function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#piecewiselinearfunction-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction_op_Implicit">Implicit(PiecewiseLinearFunction to Func(Double, Double))</a></td><td>
Converts the PiecewiseLinearFunction object to a <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func(T, TResult)</a> to start converting values.</td></tr></table>&nbsp;
<a href="#piecewiselinearfunction-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#piecewiselinearfunction-class">Back to Top</a>

## Remarks

The conversion function returned by this class uses a binary search algorithm to find the appropriate line segment to use for the calculation. Therefore, the domain must be specified either in increasing or decreasing order.

Here is an example of how to use this class.

```
Func<double, double> piecewiseLinearFunc = new PiecewiseLinearFunction()
    .SetDomain(-1, 0, 1)
    .SetRange(0, 1, 0);

Console.WriteLine(piecewiseLinearFunc(-10));   // -9
Console.WriteLine(piecewiseLinearFunc(-1));    // 0 
Console.WriteLine(piecewiseLinearFunc(-0.5));  // 0.5
Console.WriteLine(piecewiseLinearFunc(0));     // 1
Console.WriteLine(piecewiseLinearFunc(0.5));   // 0.5
Console.WriteLine(piecewiseLinearFunc(1));     // 0
Console.WriteLine(piecewiseLinearFunc(10));    // -9
```


## See Also


#### Reference
<a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation Namespace</a><br />
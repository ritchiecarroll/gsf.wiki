# InverseDistanceWeightingFunction Class
 

Represents a function for calculating values at given coordinates based on sparse data sets.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.NumericalAnalysis.Interpolation.InverseDistanceWeightingFunction<br />
**Namespace:**&nbsp;<a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class InverseDistanceWeightingFunction
```

**VB**<br />
``` VB
Public Class InverseDistanceWeightingFunction
```

**C++**<br />
``` C++
public ref class InverseDistanceWeightingFunction
```

**F#**<br />
``` F#
type InverseDistanceWeightingFunction =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.NumericalAnalysis.Interpolation.InverseDistanceWeightingFunction = function();

Type.createClass(
	'GSF.NumericalAnalysis.Interpolation.InverseDistanceWeightingFunction');
```

The InverseDistanceWeightingFunction type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction__ctor">InverseDistanceWeightingFunction</a></td><td>
Creates a new instance of the InverseDistanceWeightingFunction class.</td></tr></table>&nbsp;
<a href="#inversedistanceweightingfunction-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction_DistanceFunction">DistanceFunction</a></td><td>
Gets the function to be used to calculate the distance between two points.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction_Power">Power</a></td><td>
Gets the power applied to the inverse distance to control the speed of value's decay.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction_Values">Values</a></td><td>
Gets the collection of values of points at which the values are known.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction_XCoordinates">XCoordinates</a></td><td>
Gets the collection of x-coordinates of points at which the values are known.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction_YCoordinates">YCoordinates</a></td><td>
Gets the collection of y-coordinates of points at which the values are known.</td></tr></table>&nbsp;
<a href="#inversedistanceweightingfunction-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction_DefaultDistanceFunction">DefaultDistanceFunction</a></td><td>
Calculates the distance between two points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction_SetDistanceFunction">SetDistanceFunction</a></td><td>
Sets the function to be used to calculate the distance between two points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction_SetPower">SetPower</a></td><td>
Sets the power applied to the inverse distance to control the speed of value's decay.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction_SetValues">SetValues</a></td><td>
Sets the collection of values of points at which the values are known.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction_SetXCoordinates">SetXCoordinates</a></td><td>
Sets the collection of x-coordinates of points at which the values are known.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction_SetYCoordinates">SetYCoordinates</a></td><td>
Sets the collection of y-coordinates of points at which the values are known.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#inversedistanceweightingfunction-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_NumericalAnalysis_Interpolation_InverseDistanceWeightingFunction_op_Implicit">Implicit(InverseDistanceWeightingFunction to IDWFunc)</a></td><td>
Converts the InverseDistanceWeightingFunction object to an <a href="T_GSF_NumericalAnalysis_Interpolation_IDWFunc">IDWFunc</a> to start converting values.</td></tr></table>&nbsp;
<a href="#inversedistanceweightingfunction-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#inversedistanceweightingfunction-class">Back to Top</a>

## Remarks
Usage is similar to the <a href="T_GSF_NumericalAnalysis_Interpolation_PiecewiseLinearFunction">PiecewiseLinearFunction</a> class.

## See Also


#### Reference
<a href="N_GSF_NumericalAnalysis_Interpolation">GSF.NumericalAnalysis.Interpolation Namespace</a><br />
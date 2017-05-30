# Frame Class
 

Implementation of a basic <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.Frame<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class Frame : <a href="T_GSF_TimeSeries_IFrame">IFrame</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**VB**<br />
``` VB
Public Class Frame
	Implements <a href="T_GSF_TimeSeries_IFrame">IFrame</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="T_GSF_TimeSeries_IFrame">IFrame</a>), 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="T_GSF_TimeSeries_IFrame">IFrame</a>), <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**C++**<br />
``` C++
public ref class Frame : <a href="T_GSF_TimeSeries_IFrame">IFrame</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>^>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>^>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
```

**F#**<br />
``` F#
type Frame =  
    class
        interface <a href="T_GSF_TimeSeries_IFrame">IFrame</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_IFrame">IFrame</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Frame = function();

Type.createClass(
	'GSF.TimeSeries.Frame',
	null,
	<a href="T_GSF_TimeSeries_IFrame">GSF.TimeSeries.IFrame</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>);
```

The Frame type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Frame__ctor">Frame(Ticks, IDictionary(MeasurementKey, IMeasurement))</a></td><td>
Constructs a new Frame given the specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Frame__ctor_1">Frame(Ticks, Int32)</a></td><td>
Constructs a new Frame given the specified parameters.</td></tr></table>&nbsp;
<a href="#frame-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Frame_CreatedTimestamp">CreatedTimestamp</a></td><td>
Gets timestamp, in ticks, of when this Frame was created.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Frame_LastSortedMeasurement">LastSortedMeasurement</a></td><td>
Gets or sets reference to last measurement that was sorted into this Frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Frame_Lifespan">Lifespan</a></td><td>
Gets the life-span of this Frame since its creation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Frame_Measurements">Measurements</a></td><td>
Keyed measurements in this Frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Frame_Published">Published</a></td><td>
Gets or sets published state of this Frame (pre-processing).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Frame_SortedMeasurements">SortedMeasurements</a></td><td>
Gets or sets total number of measurements that have been sorted into this Frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Frame_Timestamp">Timestamp</a></td><td>
Gets or sets exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented in this Frame.</td></tr></table>&nbsp;
<a href="#frame-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Frame_Clone">Clone</a></td><td>
Create a copy of this Frame and its measurements.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Frame_CompareTo_1">CompareTo(Object)</a></td><td>
Compares the Frame with the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Frame_CompareTo">CompareTo(IFrame)</a></td><td>
Compares the Frame with an <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Frame_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current Frame.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Frame_Equals">Equals(IFrame)</a></td><td>
Determines whether the specified <a href="T_GSF_TimeSeries_IFrame">IFrame</a> is equal to the current Frame.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Frame_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current Frame.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#frame-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_Frame_op_Equality">Equality</a></td><td>
Compares two Frame timestamps for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_Frame_op_GreaterThan">GreaterThan</a></td><td>
Returns true if left Frame timestamp is greater than right Frame timestamp.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_Frame_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Returns true if left Frame timestamp is greater than or equal to right Frame timestamp.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_Frame_op_Inequality">Inequality</a></td><td>
Compares two Frame timestamps for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_Frame_op_LessThan">LessThan</a></td><td>
Returns true if left Frame timestamp is less than right Frame timestamp.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_Frame_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Returns true if left Frame timestamp is less than or equal to right Frame timestamp.</td></tr></table>&nbsp;
<a href="#frame-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#frame-class">Back to Top</a>

## Remarks
A frame represents a collection of measurements at a given time.

## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />
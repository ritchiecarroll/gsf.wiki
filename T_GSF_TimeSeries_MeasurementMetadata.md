# MeasurementMetadata Class
 

Represents a set of meta-data fields for <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that should rarely change.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.MeasurementMetadata<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class MeasurementMetadata
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class MeasurementMetadata
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class MeasurementMetadata
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type MeasurementMetadata =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.MeasurementMetadata = function();

Type.createClass(
	'GSF.TimeSeries.MeasurementMetadata');
```

The MeasurementMetadata type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_MeasurementMetadata__ctor">MeasurementMetadata</a></td><td>
Creates a MeasurementMetadata</td></tr></table>&nbsp;
<a href="#measurementmetadata-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_TimeSeries_MeasurementMetadata_Undefined">Undefined</a></td><td>
Represents an undefined MeasurementMetadata.</td></tr></table>&nbsp;
<a href="#measurementmetadata-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_MeasurementMetadata_ChangeAdder">ChangeAdder</a></td><td>
Creates a new instance of MeasurementMetadata using the provided *adder*. All other fields remain the same.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_MeasurementMetadata_ChangeAdderMultiplier">ChangeAdderMultiplier</a></td><td>
Creates a new instance of MeasurementMetadata using the provided *adder* and *multiplier*. All other fields remain the same.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_MeasurementMetadata_ChangeKey">ChangeKey</a></td><td>
Creates a new instance of MeasurementMetadata using the provided measurement *key*. All other fields remain the same.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_MeasurementMetadata_ChangeMeasurementValueFilter">ChangeMeasurementValueFilter</a></td><td>
Creates a new instance of MeasurementMetadata using the provided *measurementValueFilter*. All other fields remain the same.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_MeasurementMetadata_ChangeMultiplier">ChangeMultiplier</a></td><td>
Creates a new instance of MeasurementMetadata using the provided *multiplier*. All other fields remain the same.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_MeasurementMetadata_ChangeTagName">ChangeTagName</a></td><td>
Creates a new instance of MeasurementMetadata using the provided *tagName*. All other fields remain the same.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#measurementmetadata-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_MeasurementMetadata_Adder">Adder</a></td><td>
Defines an offset to add to the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_MeasurementMetadata_Key">Key</a></td><td>
Gets or sets the primary key of this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_MeasurementMetadata_MeasurementValueFilter">MeasurementValueFilter</a></td><td>
Gets or sets function used to apply a down-sampling filter over a sequence of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_MeasurementMetadata_Multiplier">Multiplier</a></td><td>
Defines a multiplicative offset to apply to the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_MeasurementMetadata_TagName">TagName</a></td><td>
Gets or sets the text based tag name of this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.</td></tr></table>&nbsp;
<a href="#measurementmetadata-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#measurementmetadata-class">Back to Top</a>

## Remarks
This class allows measurement meta-data to be quickly transferred from one <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> to another. This class is immutable, so any change to these values requires that the class be recreated.

## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />
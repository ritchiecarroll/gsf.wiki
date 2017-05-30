# TemporalMeasurement Class
 

Represents a time constrained measured value.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Measurement">GSF.TimeSeries.Measurement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.TimeSeries.TemporalMeasurement<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class TemporalMeasurement : <a href="T_GSF_TimeSeries_Measurement">Measurement</a>
```

**VB**<br />
``` VB
Public Class TemporalMeasurement
	Inherits <a href="T_GSF_TimeSeries_Measurement">Measurement</a>
```

**C++**<br />
``` C++
public ref class TemporalMeasurement : public <a href="T_GSF_TimeSeries_Measurement">Measurement</a>
```

**F#**<br />
``` F#
type TemporalMeasurement =  
    class
        inherit <a href="T_GSF_TimeSeries_Measurement">Measurement</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.TemporalMeasurement = function();

Type.createClass(
	'GSF.TimeSeries.TemporalMeasurement',
	<a href="T_GSF_TimeSeries_Measurement">GSF.TimeSeries.Measurement</a>);
```

The TemporalMeasurement type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_TemporalMeasurement__ctor_1">TemporalMeasurement(Double, Double)</a></td><td>
Constructs a new TemporalMeasurement given the specified parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_TemporalMeasurement__ctor">TemporalMeasurement(IMeasurement, Double, Double)</a></td><td>
Constructs a new TemporalMeasurement given the specified parameters.</td></tr></table>&nbsp;
<a href="#temporalmeasurement-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_Adder">Adder</a></td><td>
Gets an offset to add to the measurement value. This defaults to 0.0.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_AdjustedValue">AdjustedValue</a></td><td>
Gets the adjusted numeric value of this measurement, taking into account the specified <a href="P_GSF_TimeSeries_Measurement_Adder">Adder</a> and <a href="P_GSF_TimeSeries_Measurement_Multiplier">Multiplier</a> offsets.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_CreatedTimestamp">CreatedTimestamp</a></td><td>
Gets timestamp, in ticks, of when this <a href="T_GSF_TimeSeries_Measurement">Measurement</a> was created.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_ID">ID</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> based signal ID of the <a href="T_GSF_TimeSeries_Measurement">Measurement</a> implementation.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_Key">Key</a></td><td>
Gets the primary <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> of this <a href="T_GSF_TimeSeries_Measurement">Measurement</a> implementation.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_TemporalMeasurement_LagTime">LagTime</a></td><td>
Allowed past time deviation tolerance in seconds (can be sub-second).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_TemporalMeasurement_LeadTime">LeadTime</a></td><td>
Allowed future time deviation tolerance in seconds (can be sub-second).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_Lifespan">Lifespan</a></td><td>
Gets the life-span of this <a href="T_GSF_TimeSeries_Measurement">Measurement</a> since its creation.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_MeasurementValueFilter">MeasurementValueFilter</a></td><td>
Gets function used to apply a down-sampling filter over a sequence of <a href="T_GSF_TimeSeries_Measurement">Measurement</a> values.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_Metadata">Metadata</a></td><td>
Gets or sets associated metadata values for the <a href="T_GSF_TimeSeries_Measurement">Measurement</a> implementation.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_Multiplier">Multiplier</a></td><td>
Gets a multiplicative offset to apply to the measurement value. This defaults to 1.0.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_StateFlags">StateFlags</a></td><td>
Gets or sets <a href="T_GSF_TimeSeries_MeasurementStateFlags">MeasurementStateFlags</a> associated with this <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_TagName">TagName</a></td><td>
Gets the text based tag name of this <a href="T_GSF_TimeSeries_Measurement">Measurement</a> implementation.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_Timestamp">Timestamp</a></td><td>
Gets or sets exact timestamp, in ticks, of the data represented by this <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_Value">Value</a></td><td>
Gets or sets the raw measurement value that is not offset by <a href="P_GSF_TimeSeries_Measurement_Adder">Adder</a> and <a href="P_GSF_TimeSeries_Measurement_Multiplier">Multiplier</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr></table>&nbsp;
<a href="#temporalmeasurement-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Measurement_CompareTo_1">CompareTo(Object)</a></td><td>
Compares the <a href="T_GSF_TimeSeries_Measurement">Measurement</a> with the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Measurement_CompareTo">CompareTo(ITimeSeriesValue)</a></td><td>
Compares the <a href="T_GSF_TimeSeries_Measurement">Measurement</a> with an <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Measurement_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Measurement_Equals">Equals(ITimeSeriesValue)</a></td><td>
Determines whether the specified <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a> is equal to the current <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_TemporalMeasurement_GetAdjustedValue">GetAdjustedValue</a></td><td>
Gets numeric adjusted value of this TemporalMeasurement, constrained within specified ticks.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Measurement_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_TemporalMeasurement_GetValue">GetValue</a></td><td>
Gets numeric value of this TemporalMeasurement, constrained within specified ticks.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_TemporalMeasurement_SetValue">SetValue</a></td><td>
Sets numeric value and timestamp, as ticks, of this TemporalMeasurement.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Measurement_ToString">ToString()</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr></table>&nbsp;
<a href="#temporalmeasurement-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#temporalmeasurement-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />
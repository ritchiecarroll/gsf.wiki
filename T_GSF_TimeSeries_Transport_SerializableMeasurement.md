# SerializableMeasurement Class
 

Represents a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that can be serialized.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Measurement">GSF.TimeSeries.Measurement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.TimeSeries.Transport.SerializableMeasurement<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class SerializableMeasurement : <a href="T_GSF_TimeSeries_Measurement">Measurement</a>, 
	<a href="T_GSF_TimeSeries_Transport_IBinaryMeasurement">IBinaryMeasurement</a>, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>, <a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>, <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**VB**<br />
``` VB
Public Class SerializableMeasurement
	Inherits <a href="T_GSF_TimeSeries_Measurement">Measurement</a>
	Implements <a href="T_GSF_TimeSeries_Transport_IBinaryMeasurement">IBinaryMeasurement</a>, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>, <a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>), 
	<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>), <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>), 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**C++**<br />
``` C++
public ref class SerializableMeasurement : public <a href="T_GSF_TimeSeries_Measurement">Measurement</a>, 
	<a href="T_GSF_TimeSeries_Transport_IBinaryMeasurement">IBinaryMeasurement</a>, <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>, <a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>, <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>^>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>^>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**F#**<br />
``` F#
type SerializableMeasurement =  
    class
        inherit <a href="T_GSF_TimeSeries_Measurement">Measurement</a>
        interface <a href="T_GSF_TimeSeries_Transport_IBinaryMeasurement">IBinaryMeasurement</a>
        interface <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>
        interface <a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>>
        interface <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
        interface <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.SerializableMeasurement = function();

Type.createClass(
	'GSF.TimeSeries.Transport.SerializableMeasurement',
	<a href="T_GSF_TimeSeries_Measurement">GSF.TimeSeries.Measurement</a>,
	<a href="T_GSF_TimeSeries_Transport_IBinaryMeasurement">GSF.TimeSeries.Transport.IBinaryMeasurement</a>,
	<a href="T_GSF_TimeSeries_IMeasurement">GSF.TimeSeries.IMeasurement</a>,
	<a href="T_GSF_TimeSeries_ITimeSeriesValue_1">GSF.TimeSeries.ITimeSeriesValue`1</a>,
	<a href="T_GSF_TimeSeries_ITimeSeriesValue">GSF.TimeSeries.ITimeSeriesValue</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>,
	<a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a>);
```

The SerializableMeasurement type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_SerializableMeasurement__ctor_1">SerializableMeasurement(Encoding)</a></td><td>
Creates a new SerializableMeasurement.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_SerializableMeasurement__ctor">SerializableMeasurement(IMeasurement, Encoding)</a></td><td>
Creates a new SerializableMeasurement from an existing <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.</td></tr></table>&nbsp;
<a href="#serializablemeasurement-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_Adder">Adder</a></td><td>
Gets an offset to add to the measurement value. This defaults to 0.0.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_AdjustedValue">AdjustedValue</a></td><td>
Gets the adjusted numeric value of this measurement, taking into account the specified <a href="P_GSF_TimeSeries_Measurement_Adder">Adder</a> and <a href="P_GSF_TimeSeries_Measurement_Multiplier">Multiplier</a> offsets.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SerializableMeasurement_BinaryLength">BinaryLength</a></td><td>
Gets the length of the SerializableMeasurement.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_CreatedTimestamp">CreatedTimestamp</a></td><td>
Gets timestamp, in ticks, of when this <a href="T_GSF_TimeSeries_Measurement">Measurement</a> was created.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_ID">ID</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> based signal ID of the <a href="T_GSF_TimeSeries_Measurement">Measurement</a> implementation.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_Key">Key</a></td><td>
Gets the primary <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> of this <a href="T_GSF_TimeSeries_Measurement">Measurement</a> implementation.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Measurement_Lifespan">Lifespan</a></td><td>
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
<a href="#serializablemeasurement-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_SerializableMeasurement_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the SerializableMeasurement and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Measurement_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_SerializableMeasurement_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes SerializableMeasurement from the specified binary image.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Measurement_ToString">ToString()</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents the current <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.)</td></tr></table>&nbsp;
<a href="#serializablemeasurement-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_SerializableMeasurement_FixedLength">FixedLength</a></td><td>
Fixed byte length of a SerializableMeasurement.</td></tr></table>&nbsp;
<a href="#serializablemeasurement-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_BinaryImage">BinaryImage</a></td><td>
Returns a binary image of an object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_CopyBinaryImageToStream">CopyBinaryImageToStream</a></td><td>
Copies binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_PhasorProtocols_Common_CopyImage">CopyImage</a></td><td>
This is a common optimized block copy function for any kind of data.
 (Defined by <a href="T_GSF_PhasorProtocols_Common">Common</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_GetSignalType">GetSignalType</a></td><td>
Gets a unique (run-time only) signal type ID for the given *measurement* useful for sorting.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Historian_QualityExtensions_HistorianQuality">HistorianQuality</a></td><td>
Gets a <a href="T_GSF_Historian_Quality">Quality</a> value from a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.
 (Defined by <a href="T_GSF_Historian_QualityExtensions">QualityExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_IsCalculated">IsCalculated</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_MeasurementStateFlags">CalculatedValue</a> is set.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_IsDiscarded">IsDiscarded</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_MeasurementStateFlags">DiscardedValue</a> is set.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_ParseBinaryImageFromStream">ParseBinaryImageFromStream</a></td><td>
Parses binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_RuntimeSignalID">RuntimeSignalID</a></td><td>
Returns the measurement ID if defined, otherwise the run-time signal ID associated with the measurement key.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_SetAdder">SetAdder</a></td><td>
Sets the adder (i.e., "b" of y = mx + b) for a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_SetKey">SetKey</a></td><td>
Sets the associated <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> for a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_SetMultiplier">SetMultiplier</a></td><td>
Sets the multiplier (i.e., "m" of y = mx + b) for a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_SetTagName">SetTagName</a></td><td>
Sets the tag name for a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_TimestampQualityIsGood">TimestampQualityIsGood</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_MeasurementStateFlags">BadTime</a> is not set.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_ValueQualityIsGood">ValueQualityIsGood</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_MeasurementStateFlags">BadData</a> is not set.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr></table>&nbsp;
<a href="#serializablemeasurement-class">Back to Top</a>

## Remarks
This measurement implementation is serialized through <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> to allow complete control of binary format. All measurement properties are serialized at their full resolution and no attempt is made to optimize the binary image for purposes of size reduction.

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
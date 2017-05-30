# IBinaryMeasurement Interface
 

Defines a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that supports <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IBinaryMeasurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>, 
	<a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>, <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**VB**<br />
``` VB
Public Interface IBinaryMeasurement
	Inherits <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>, <a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>), <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>), <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>), <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**C++**<br />
``` C++
public interface class IBinaryMeasurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>, 
	<a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue</a><<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>, <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>^>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>^>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
```

**F#**<br />
``` F#
type IBinaryMeasurement =  
    interface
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
GSF.TimeSeries.Transport.IBinaryMeasurement = function();
GSF.TimeSeries.Transport.IBinaryMeasurement.createInterface('GSF.TimeSeries.Transport.IBinaryMeasurement');
```

The IBinaryMeasurement type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IMeasurement_Adder">Adder</a></td><td>
Defines an offset to add to the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.
 (Inherited from <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IMeasurement_AdjustedValue">AdjustedValue</a></td><td>
Gets the adjusted numeric value of this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>, taking into account the specified <a href="P_GSF_TimeSeries_IMeasurement_Adder">Adder</a> and <a href="P_GSF_TimeSeries_IMeasurement_Multiplier">Multiplier</a> offsets.
 (Inherited from <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a></td><td>
Gets the length of the binary image.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IMeasurement_CreatedTimestamp">CreatedTimestamp</a></td><td>
Gets timestamp, in ticks, of when this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> was created.
 (Inherited from <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ITimeSeriesValue_ID">ID</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> based signal ID of this <a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue(T)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IMeasurement_Key">Key</a></td><td>
Gets or sets the primary key of this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.
 (Inherited from <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IMeasurement_Lifespan">Lifespan</a></td><td>
Gets the life-span of this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> since its creation.
 (Inherited from <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IMeasurement_MeasurementValueFilter">MeasurementValueFilter</a></td><td>
Gets or sets function used to apply a down-sampling filter over a sequence of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values.
 (Inherited from <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IMeasurement_Metadata">Metadata</a></td><td>
Gets or sets associated metadata values for the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> .
 (Inherited from <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IMeasurement_Multiplier">Multiplier</a></td><td>
Defines a multiplicative offset to apply to the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.
 (Inherited from <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IMeasurement_StateFlags">StateFlags</a></td><td>
Gets or sets <a href="T_GSF_TimeSeries_MeasurementStateFlags">MeasurementStateFlags</a> associated with this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.
 (Inherited from <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IMeasurement_TagName">TagName</a></td><td>
Gets or sets the text based tag name of this <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.
 (Inherited from <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ITimeSeriesValue_Timestamp">Timestamp</a></td><td>
Gets or sets exact timestamp, in ticks, of the data represented by this <a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue(T)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ITimeSeriesValue_1_Value">Value</a></td><td>
Gets or sets the raw typed value of this <a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue(T)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue(T)</a>.)</td></tr></table>&nbsp;
<a href="#ibinarymeasurement-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4ah99705" target="_blank">CompareTo(Object)</a></td><td>
Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">CompareTo(T)</a></td><td>
Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_blank">Equals</a></td><td>
Indicates whether the current object is equal to another object of the same type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImage_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the object and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ITimeSeriesValue_GetHashCode">GetHashCode</a></td><td>
Get the hash code for the <a href="P_GSF_TimeSeries_ITimeSeriesValue_ID">ID</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImage_ParseBinaryImage">ParseBinaryImage</a></td><td>
Initializes object by parsing the specified *buffer* containing a binary image.
 (Inherited from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.)</td></tr></table>&nbsp;
<a href="#ibinarymeasurement-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_BinaryImage">BinaryImage</a></td><td>
Returns a binary image of an object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Parsing_ISupportBinaryImageExtensions_CopyBinaryImageToStream">CopyBinaryImageToStream</a></td><td>
Copies binary image of object that implements <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_PhasorProtocols_Common_CopyImage">CopyImage</a></td><td>
This is a common optimized block copy function for any kind of data.
 (Defined by <a href="T_GSF_PhasorProtocols_Common">Common</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_GetSignalType">GetSignalType</a></td><td>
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
<a href="#ibinarymeasurement-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
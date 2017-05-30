# IMeasurement Methods
 

The <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4ah99705" target="_blank">CompareTo(Object)</a></td><td>
Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">CompareTo(T)</a></td><td>
Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_blank">Equals</a></td><td>
Indicates whether the current object is equal to another object of the same type.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ITimeSeriesValue_GetHashCode">GetHashCode</a></td><td>
Get the hash code for the <a href="P_GSF_TimeSeries_ITimeSeriesValue_ID">ID</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>.)</td></tr></table>&nbsp;
<a href="#imeasurement-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_GetSignalType">GetSignalType</a></td><td>
Gets a unique (run-time only) signal type ID for the given *measurement* useful for sorting.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Historian_QualityExtensions_HistorianQuality">HistorianQuality</a></td><td>
Gets a <a href="T_GSF_Historian_Quality">Quality</a> value from a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> value.
 (Defined by <a href="T_GSF_Historian_QualityExtensions">QualityExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_IsCalculated">IsCalculated</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_MeasurementStateFlags">CalculatedValue</a> is set.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_IsDiscarded">IsDiscarded</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_MeasurementStateFlags">DiscardedValue</a> is set.
 (Defined by <a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_RuntimeSignalID">RuntimeSignalID</a></td><td>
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
<a href="#imeasurement-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement Interface</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />
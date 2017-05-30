# TemporalMeasurement Properties
 

The <a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a> type exposes the following members.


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
<a href="#temporalmeasurement-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />
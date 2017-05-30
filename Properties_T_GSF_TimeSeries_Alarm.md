# Alarm Properties
 

The <a href="T_GSF_TimeSeries_Alarm">Alarm</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_AssociatedMeasurementID">AssociatedMeasurementID</a></td><td>
Gets or sets the identification number of the measurements generated for alarm events.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_Cause">Cause</a></td><td>
Gets the most recent measurement that caused the alarm to be raised.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_Delay">Delay</a></td><td>
Gets or sets the amount of time that the signal must be exhibiting alarming behavior before the alarm is raised.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_Description">Description</a></td><td>
Gets or sets the description of the alarm.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_Hysteresis">Hysteresis</a></td><td>
Gets or sets the hysteresis used when clearing alarms. This value is only relevant in greater than (or equal) and less than (or equal) operations.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_ID">ID</a></td><td>
Gets or sets the identification number of the alarm.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_Operation">Operation</a></td><td>
Gets or sets the operation to be performed when testing values from the incoming signal.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_SetPoint">SetPoint</a></td><td>
Gets or sets the value to be compared against the signal to determine whether to raise the alarm. This value is irrelevant for the <a href="T_GSF_TimeSeries_AlarmOperation">Flatline</a> operation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_Severity">Severity</a></td><td>
Gets or sets the severity of the alarm.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_SignalID">SignalID</a></td><td>
Gets or sets the identification number of the signal whose value is monitored by the alarm.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_State">State</a></td><td>
Gets or sets the current state of the alarm (raised or cleared).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_TagName">TagName</a></td><td>
Gets or sets the tag name of the alarm.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_TimeRaised">TimeRaised</a></td><td>
Gets or sets the timestamp of the most recent measurement that caused the alarm to be raised.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Alarm_Tolerance">Tolerance</a></td><td>
Gets or sets a tolerance window around the <a href="P_GSF_TimeSeries_Alarm_SetPoint">SetPoint</a> to use when comparing against the value of the signal. This value is only relevant for the <a href="T_GSF_TimeSeries_AlarmOperation">Equal</a> and <a href="T_GSF_TimeSeries_AlarmOperation">NotEqual</a> operations.</td></tr></table>&nbsp;
<a href="#alarm-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Alarm">Alarm Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />
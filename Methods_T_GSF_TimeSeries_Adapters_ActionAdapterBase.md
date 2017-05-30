# ActionAdapterBase Methods
 

The <a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_AssignMeasurementToFrame">AssignMeasurementToFrame</a></td><td>
Assigns <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> to its associated <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_CreateNewFrame">CreateNewFrame</a></td><td>
Creates a new <a href="T_GSF_TimeSeries_IFrame">IFrame</a> for the given *timestamp*.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a> object.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase</a> object and optionally releases the managed resources.
 (Overrides <a href="M_GSF_TimeSeries_ConcentratorBase_Dispose_1">ConcentratorBase.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_ExamineQueueState">ExamineQueueState</a></td><td>
Examines the concentrator frame queue state of the <a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a> object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current <a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_GetShortStatus">GetShortStatus</a></td><td>
Gets a short one-line status of this <a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_Initialize">Initialize</a></td><td>
Initializes <a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_MillisecondsFromRealTime">MillisecondsFromRealTime</a></td><td>
Returns the deviation, in milliseconds, that the given number of ticks is from real-time (i.e., <a href="P_GSF_TimeSeries_ConcentratorBase_RealTime">RealTime</a>).
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_OnConfigurationChanged">OnConfigurationChanged</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_ActionAdapterBase_ConfigurationChanged">ConfigurationChanged</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_OnDiscardingMeasurements">OnDiscardingMeasurements</a></td><td>
Raises the <a href="E_GSF_TimeSeries_ConcentratorBase_DiscardingMeasurements">DiscardingMeasurements</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_OnInputMeasurementKeysUpdated">OnInputMeasurementKeysUpdated</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_ActionAdapterBase_InputMeasurementKeysUpdated">InputMeasurementKeysUpdated</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_OnNewMeasurements">OnNewMeasurements</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_ActionAdapterBase_NewMeasurements">NewMeasurements</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_OnOutputMeasurementsUpdated">OnOutputMeasurementsUpdated</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_ActionAdapterBase_OutputMeasurementsUpdated">OutputMeasurementsUpdated</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_OnProcessException_1">OnProcessException(Exception)</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_ConcentratorBase_ProcessException">ProcessException</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_OnProcessException">OnProcessException(MessageLevel, Exception, String, MessageFlags)</a></td><td>
Raises the <a href="E_GSF_TimeSeries_ConcentratorBase_ProcessException">ProcessException</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_OnStatusMessage_1">OnStatusMessage(String)</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_ActionAdapterBase_StatusMessage">StatusMessage</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_OnStatusMessage_2">OnStatusMessage(String, Object[])</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_ActionAdapterBase_StatusMessage">StatusMessage</a> event with a formatted status message.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_OnStatusMessage">OnStatusMessage(MessageLevel, String, String, MessageFlags)</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_ActionAdapterBase_StatusMessage">StatusMessage</a> event and sends this data to the <a href="T_GSF_Diagnostics_Logger">Logger</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_OnUnpublishedSamples">OnUnpublishedSamples</a></td><td>
Raises the <a href="E_GSF_TimeSeries_ConcentratorBase_UnpublishedSamples">UnpublishedSamples</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_PublishFrame">PublishFrame</a></td><td>
Publish <a href="T_GSF_TimeSeries_IFrame">IFrame</a> of time-aligned collection of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values that arrived within the concentrator's defined <a href="P_GSF_TimeSeries_ConcentratorBase_LagTime">LagTime</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_QueueMeasurementsForProcessing">QueueMeasurementsForProcessing</a></td><td>
Queues a collection of measurements for processing. Measurements are automatically filtered to the defined <a href="P_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeys">InputMeasurementKeys</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_ResetStatistics">ResetStatistics</a></td><td>
Resets the statistics of the <a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase</a>.
 (Overrides <a href="M_GSF_TimeSeries_ConcentratorBase_ResetStatistics">ConcentratorBase.ResetStatistics()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_SecondsFromRealTime">SecondsFromRealTime</a></td><td>
Returns the deviation, in seconds, that the given number of ticks is from real-time (i.e., <a href="P_GSF_TimeSeries_ConcentratorBase_RealTime">RealTime</a>).
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_SetInitializedState">SetInitializedState</a></td><td>
Manually sets the initialized state of the <a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_SetTemporalConstraint">SetTemporalConstraint</a></td><td>
Defines a temporal processing constraint for the adapter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_SortMeasurement">SortMeasurement</a></td><td>
Sorts the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> placing the data point in its proper <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_SortMeasurements">SortMeasurements</a></td><td>
Sorts each <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> placing each data point in its proper <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_Start">Start</a></td><td>
Starts the <a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase</a> or restarts it if it is already running.
 (Overrides <a href="M_GSF_TimeSeries_ConcentratorBase_Start">ConcentratorBase.Start()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_Stop">Stop</a></td><td>
Stops the <a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase</a>.
 (Overrides <a href="M_GSF_TimeSeries_ConcentratorBase_Stop">ConcentratorBase.Stop()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_TryGetMinimumNeededMeasurements">TryGetMinimumNeededMeasurements</a></td><td>
Attempts to retrieve the minimum needed number of measurements from the frame (as specified by MinimumMeasurementsToUse)</td></tr></table>&nbsp;
<a href="#actionadapterbase-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapterExtensions_InputMeasurementKeys">InputMeasurementKeys</a></td><td>
Returns the <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> values of the <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> input measurements.
 (Defined by <a href="T_GSF_TimeSeries_Adapters_IAdapterExtensions">IAdapterExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapterExtensions_OutputMeasurementKeys">OutputMeasurementKeys</a></td><td>
Returns the <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> values of the <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> output measurements.
 (Defined by <a href="T_GSF_TimeSeries_Adapters_IAdapterExtensions">IAdapterExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapterExtensions_TemporalConstraintIsDefined">TemporalConstraintIsDefined</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> has a temporal constraint defined, i.e., either <a href="P_GSF_TimeSeries_Adapters_IAdapter_StartTimeConstraint">StartTimeConstraint</a> or <a href="P_GSF_TimeSeries_Adapters_IAdapter_StopTimeConstraint">StopTimeConstraint</a> is not set to its default value.
 (Defined by <a href="T_GSF_TimeSeries_Adapters_IAdapterExtensions">IAdapterExtensions</a>.)</td></tr></table>&nbsp;
<a href="#actionadapterbase-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />
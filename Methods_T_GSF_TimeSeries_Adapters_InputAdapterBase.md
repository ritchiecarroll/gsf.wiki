# InputAdapterBase Methods
 

The <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_AttemptConnection">AttemptConnection</a></td><td>
Attempts to connect to data input source.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_AttemptDisconnection">AttemptDisconnection</a></td><td>
Attempts to disconnect from data input source.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> object.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a> object and optionally releases the managed resources.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterBase_Dispose_1">AdapterBase.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_GetShortStatus">GetShortStatus</a></td><td>
Gets a short one-line status of this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_IncrementProcessedMeasurements">IncrementProcessedMeasurements</a></td><td>
Safely increments the total processed measurements.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_Initialize">Initialize</a></td><td>
Initializes <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterBase_Initialize">AdapterBase.Initialize()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnConfigurationChanged">OnConfigurationChanged</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterBase_ConfigurationChanged">ConfigurationChanged</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_OnConnected">OnConnected</a></td><td>
Called when data input source connection is established.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_OnDisconnected">OnDisconnected</a></td><td>
Called when data input source is disconnected.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnInputMeasurementKeysUpdated">OnInputMeasurementKeysUpdated</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterBase_InputMeasurementKeysUpdated">InputMeasurementKeysUpdated</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_OnNewMeasurements">OnNewMeasurements</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_InputAdapterBase_NewMeasurements">NewMeasurements</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnOutputMeasurementsUpdated">OnOutputMeasurementsUpdated</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterBase_OutputMeasurementsUpdated">OutputMeasurementsUpdated</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnProcessException_1">OnProcessException(Exception)</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_ProcessException">ProcessException</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnProcessException">OnProcessException(MessageLevel, Exception, String, MessageFlags)</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_ProcessException">ProcessException</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_OnProcessingComplete">OnProcessingComplete</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_InputAdapterBase_ProcessingComplete">ProcessingComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnStatusMessage_1">OnStatusMessage(String)</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_StatusMessage">StatusMessage</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnStatusMessage_2">OnStatusMessage(String, Object[])</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_StatusMessage">StatusMessage</a> event with a formatted status message.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnStatusMessage">OnStatusMessage(MessageLevel, String, String, MessageFlags)</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_StatusMessage">StatusMessage</a> event and sends this data to the <a href="T_GSF_Diagnostics_Logger">Logger</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_SetInitializedState">SetInitializedState</a></td><td>
Manually sets the initialized state of the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_SetTemporalConstraint">SetTemporalConstraint</a></td><td>
Defines a temporal processing constraint for the adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_Start">Start</a></td><td>
Starts this <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a> and initiates connection cycle to data input source.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterBase_Start">AdapterBase.Start()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_Stop">Stop</a></td><td>
Stops this <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a> and disconnects from data input source.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterBase_Stop">AdapterBase.Stop()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#inputadapterbase-methods">Back to Top</a>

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
<a href="#inputadapterbase-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />
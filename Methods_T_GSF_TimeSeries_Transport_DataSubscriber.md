# DataSubscriber Methods
 

The <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_AttemptConnection">AttemptConnection</a></td><td>
Attempts to connect to this <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a>.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_AttemptConnection">InputAdapterBase.AttemptConnection()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_AttemptDisconnection">AttemptDisconnection</a></td><td>
Attempts to disconnect from this <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a>.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_AttemptDisconnection">InputAdapterBase.AttemptDisconnection()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_Authenticate">Authenticate</a></td><td>
Authenticates subscriber to a data publisher.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> object.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a> object and optionally releases the managed resources.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_Dispose">InputAdapterBase.Dispose(Boolean)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_DisposeLocalConcentrator">DisposeLocalConcentrator</a></td><td>
Disposes of any previously defined local concentrator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_DumpOutageLog">DumpOutageLog</a></td><td>
Displays the contents of the outage log.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_GetAuthorizedSignalIDs">GetAuthorizedSignalIDs</a></td><td>
Returns the measurements signal IDs that were authorized after the last successful subscription request.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_GetDataGapRecoverySubscriptionStatus">GetDataGapRecoverySubscriptionStatus</a></td><td>
Gets the status of the temporal <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a> used by the data gap recovery module.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_GetLoggingPath">GetLoggingPath</a></td><td>
Gets file path for any defined logging path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_GetShortStatus">GetShortStatus</a></td><td>
Gets a short one-line status of this <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a>.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterBase_GetShortStatus">AdapterBase.GetShortStatus(Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_GetUnauthorizedSignalIDs">GetUnauthorizedSignalIDs</a></td><td>
Returns the measurements signal IDs that were unauthorized after the last successful subscription request.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_IncrementProcessedMeasurements">IncrementProcessedMeasurements</a></td><td>
Safely increments the total processed measurements.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_Initialize">Initialize</a></td><td>
Initializes <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a>.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_Initialize">InputAdapterBase.Initialize()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_InterpretResponseMessage">InterpretResponseMessage</a></td><td>
Get message from string based response.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_LocallySynchronizedSubscribe">LocallySynchronizedSubscribe</a></td><td> **Obsolete. **
Subscribes (or re-subscribes) to a data publisher for a locally synchronized set of data points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_LogDataGap">LogDataGap</a></td><td>
Log a data gap for data gap recovery.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnConfigurationChanged">OnConfigurationChanged</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterBase_ConfigurationChanged">ConfigurationChanged</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_OnConnected">OnConnected</a></td><td>
Called when data input source connection is established.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_OnConnectionAuthenticated">OnConnectionAuthenticated</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_ConnectionAuthenticated">ConnectionAuthenticated</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_OnConnectionEstablished">OnConnectionEstablished</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_ConnectionEstablished">ConnectionEstablished</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_OnConnectionTerminated">OnConnectionTerminated</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_ConnectionTerminated">ConnectionTerminated</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_OnDataStartTime">OnDataStartTime</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_DataStartTime">DataStartTime</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_OnDisconnected">OnDisconnected</a></td><td>
Called when data input source is disconnected.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnInputMeasurementKeysUpdated">OnInputMeasurementKeysUpdated</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterBase_InputMeasurementKeysUpdated">InputMeasurementKeysUpdated</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_OnMetaDataReceived">OnMetaDataReceived</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_MetaDataReceived">MetaDataReceived</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_OnNewMeasurements">OnNewMeasurements</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_InputAdapterBase_NewMeasurements">NewMeasurements</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_OnNotificationReceived">OnNotificationReceived</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_NotificationReceived">NotificationReceived</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnOutputMeasurementsUpdated">OnOutputMeasurementsUpdated</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterBase_OutputMeasurementsUpdated">OutputMeasurementsUpdated</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnProcessException_1">OnProcessException(Exception)</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_ProcessException">ProcessException</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_OnProcessException">OnProcessException(MessageLevel, Exception, String, MessageFlags)</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterBase_ProcessException">ProcessException</a> event.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnProcessException">AdapterBase.OnProcessException(MessageLevel, Exception, String, MessageFlags)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_OnProcessingComplete">OnProcessingComplete()</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_InputAdapterBase_ProcessingComplete">ProcessingComplete</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_OnProcessingComplete">OnProcessingComplete(String)</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_ProcessingComplete">ProcessingComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_OnReceivedServerResponse">OnReceivedServerResponse</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_ReceivedServerResponse">ReceivedServerResponse</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_OnReceivedUserCommandResponse">OnReceivedUserCommandResponse</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_ReceivedUserCommandResponse">ReceivedUserCommandResponse</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_OnServerConfigurationChanged">OnServerConfigurationChanged</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataSubscriber_ServerConfigurationChanged">ServerConfigurationChanged</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnStatusMessage_1">OnStatusMessage(String)</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_StatusMessage">StatusMessage</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnStatusMessage_2">OnStatusMessage(String, Object[])</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_StatusMessage">StatusMessage</a> event with a formatted status message.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnStatusMessage">OnStatusMessage(MessageLevel, String, String, MessageFlags)</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_StatusMessage">StatusMessage</a> event and sends this data to the <a href="T_GSF_Diagnostics_Logger">Logger</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_RefreshMetadata">RefreshMetadata</a></td><td>
Initiate a meta-data refresh.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_RemotelySynchronizedSubscribe">RemotelySynchronizedSubscribe</a></td><td> **Obsolete. **
Subscribes (or re-subscribes) to a data publisher for a remotely synchronized set of data points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_RemoveDataGap">RemoveDataGap</a></td><td>
Remove a data gap from data gap recovery.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_ResetLifetimeCounters">ResetLifetimeCounters</a></td><td>
Resets the counters for the lifetime statistics without interrupting the adapter's operations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_SendServerCommand">SendServerCommand(ServerCommand, Byte[])</a></td><td>
Sends a server command to the publisher connection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_SendServerCommand_1">SendServerCommand(ServerCommand, String)</a></td><td>
Sends a server command to the publisher connection with associated *message* data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_SetInitializedState">SetInitializedState</a></td><td>
Manually sets the initialized state of the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_SetTemporalConstraint">SetTemporalConstraint</a></td><td>
Defines a temporal processing constraint for the adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_Start">Start</a></td><td>
Starts this <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a> and initiates connection cycle to data input source.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_Stop">Stop</a></td><td>
Stops this <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a> and disconnects from data input source.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_Subscribe">Subscribe(SubscriptionInfo)</a></td><td>
Subscribes (or re-subscribes) to a data publisher for a set of data points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_Subscribe_1">Subscribe(Boolean, Boolean, String)</a></td><td>
Subscribes (or re-subscribes) to a data publisher for a set of data points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_SynchronizedSubscribe">SynchronizedSubscribe</a></td><td>
Subscribes (or re-subscribes) to a data publisher for a synchronized set of data points.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_SynchronizeMetadata">SynchronizeMetadata()</a></td><td>
Handles meta-data synchronization to local system.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_SynchronizeMetadata_1">SynchronizeMetadata(DataSet)</a></td><td>
Spawn meta-data synchronization.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_Unsubscribe">Unsubscribe</a></td><td>
Unsubscribes from a data publisher.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_UnsynchronizedSubscribe">UnsynchronizedSubscribe(UnsynchronizedSubscriptionInfo)</a></td><td>
Subscribes (or re-subscribes) to a data publisher for an unsynchronized set of data points.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_UnsynchronizedSubscribe_1">UnsynchronizedSubscribe(Boolean, Boolean, String, String, Boolean, Double, Double, Boolean, String, String, String, Int32, String, Int32)</a></td><td> **Obsolete. **
Subscribes (or re-subscribes) to a data publisher for an unsynchronized set of data points.</td></tr></table>&nbsp;
<a href="#datasubscriber-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#datasubscriber-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
# IClientSubscription Methods
 

The <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_IClientSubscription_ConfirmBufferBlock">ConfirmBufferBlock</a></td><td>
Handles the confirmation message received from the subscriber to indicate that a buffer block was received.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapter_GetShortStatus">GetShortStatus</a></td><td>
Gets a short one-line adapter status.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ISupportLifecycle_Initialize">Initialize</a></td><td>
Initializes the state of the object.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_IClientSubscription_OnProcessException">OnProcessException</a></td><td>
Explicitly raises the <a href="E_GSF_TimeSeries_Adapters_IAdapter_ProcessException">ProcessException</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_IClientSubscription_OnProcessingCompleted">OnProcessingCompleted</a></td><td>
Explicitly raises the <a href="E_GSF_TimeSeries_Adapters_IInputAdapter_ProcessingComplete">ProcessingComplete</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_IClientSubscription_OnStatusMessage">OnStatusMessage</a></td><td>
Explicitly raises the <a href="E_GSF_TimeSeries_Adapters_IAdapter_StatusMessage">StatusMessage</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IActionAdapter_QueueMeasurementsForProcessing">QueueMeasurementsForProcessing</a></td><td>
Queues measurements for processing. Measurements are automatically filtered to the defined <a href="P_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeys">InputMeasurementKeys</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapter_SetTemporalConstraint">SetTemporalConstraint</a></td><td>
Defines a temporal processing constraint for the adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapter_Start">Start</a></td><td>
Starts the adapter, if it is not already running.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapter_Stop">Stop</a></td><td>
Stops the adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr></table>&nbsp;
<a href="#iclientsubscription-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Transport_IClientSubscriptionExtensions_CreateTemporalSession">CreateTemporalSession</a></td><td>
Returns a new temporal <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> for a <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>.
 (Defined by <a href="T_GSF_TimeSeries_Transport_IClientSubscriptionExtensions">IClientSubscriptionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Transport_IClientSubscriptionExtensions_DisposeTemporalSession">DisposeTemporalSession</a></td><td>
Disposes a temporal <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> created using <a href="M_GSF_TimeSeries_Transport_IClientSubscriptionExtensions_CreateTemporalSession">CreateTemporalSession(IClientSubscription)</a>.
 (Defined by <a href="T_GSF_TimeSeries_Transport_IClientSubscriptionExtensions">IClientSubscriptionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapterExtensions_InputMeasurementKeys">InputMeasurementKeys</a></td><td>
Returns the <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> values of the <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> input measurements.
 (Defined by <a href="T_GSF_TimeSeries_Adapters_IAdapterExtensions">IAdapterExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapterExtensions_OutputMeasurementKeys">OutputMeasurementKeys</a></td><td>
Returns the <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> values of the <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> output measurements.
 (Defined by <a href="T_GSF_TimeSeries_Adapters_IAdapterExtensions">IAdapterExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapterExtensions_TemporalConstraintIsDefined">TemporalConstraintIsDefined</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> has a temporal constraint defined, i.e., either <a href="P_GSF_TimeSeries_Adapters_IAdapter_StartTimeConstraint">StartTimeConstraint</a> or <a href="P_GSF_TimeSeries_Adapters_IAdapter_StopTimeConstraint">StopTimeConstraint</a> is not set to its default value.
 (Defined by <a href="T_GSF_TimeSeries_Adapters_IAdapterExtensions">IAdapterExtensions</a>.)</td></tr></table>&nbsp;
<a href="#iclientsubscription-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription Interface</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
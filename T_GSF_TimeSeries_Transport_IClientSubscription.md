# IClientSubscription Interface
 

Represents a common set of interfaces for a client adapter subscription to the <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IClientSubscription : <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>, 
	<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**VB**<br />
``` VB
Public Interface IClientSubscription
	Inherits <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>, <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**C++**<br />
``` C++
public interface class IClientSubscription : <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>, 
	<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**F#**<br />
``` F#
type IClientSubscription =  
    interface
        interface <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>
        interface <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.IClientSubscription = function();
GSF.TimeSeries.Transport.IClientSubscription.createInterface('GSF.TimeSeries.Transport.IClientSubscription');
```

The IClientSubscription type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_AutoStart">AutoStart</a></td><td>
Gets or sets flag indicating if adapter should automatically start or connect on demand.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_IClientSubscription_ClientID">ClientID</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> client TCP connection identifier of this IClientSubscription.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_IClientSubscription_CompressionStrength">CompressionStrength</a></td><td>
Gets or sets the compression strength value to use when <a href="P_GSF_TimeSeries_Transport_IClientSubscription_UsePayloadCompression">UsePayloadCompression</a> is `true` for this IClientSubscription.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_ConnectionInfo">ConnectionInfo</a></td><td>
Gets connection info for adapter, if any.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_ConnectionString">ConnectionString</a></td><td>
Gets or sets key/value pair connection information specific to <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_DataSource">DataSource</a></td><td>
Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> based data source available to <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the object is enabled.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_ID">ID</a></td><td>
Gets or sets the numeric ID associated with this <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_InitializationTimeout">InitializationTimeout</a></td><td>
Gets or sets maximum time system will wait during <a href="M_GSF_TimeSeries_Adapters_IAdapter_Start">Start()</a> for initialization.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_Initialized">Initialized</a></td><td>
Gets or sets flag indicating if the adapter has been initialized successfully.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeys">InputMeasurementKeys</a></td><td>
Gets or sets primary keys of input measurements the adapter expects.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IActionAdapter_InputSourceIDs">InputSourceIDs</a></td><td>
Gets or sets <a href="P_GSF_TimeSeries_MeasurementKey_Source">Source</a> values used to filter input measurement keys.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_IClientSubscription_MeasurementReportingInterval">MeasurementReportingInterval</a></td><td>
Gets or sets the measurement reporting interval.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_Name">Name</a></td><td>
Gets or sets name of this <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_OutputMeasurements">OutputMeasurements</a></td><td>
Gets or sets output measurements that the adapter will produce, if any.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IActionAdapter_OutputSourceIDs">OutputSourceIDs</a></td><td>
Gets or sets <a href="P_GSF_TimeSeries_MeasurementKey_Source">Source</a> values used to filter output measurements.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_ProcessedMeasurements">ProcessedMeasurements</a></td><td>
Gets the total number of measurements processed thus far by the <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_ProcessingInterval">ProcessingInterval</a></td><td>
Gets or sets the desired processing interval, in milliseconds, for the adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_IClientSubscription_RequestedInputFilter">RequestedInputFilter</a></td><td>
Gets the input filter requested by the subscriber when establishing this IClientSubscription.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IActionAdapter_RequestedInputMeasurementKeys">RequestedInputMeasurementKeys</a></td><td>
Gets or sets input measurement keys that are requested by other adapters based on what adapter says it can provide.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IActionAdapter_RequestedOutputMeasurementKeys">RequestedOutputMeasurementKeys</a></td><td>
Gets or sets output measurement keys that are requested by other adapters based on what adapter says it can provide.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IActionAdapter_RespectInputDemands">RespectInputDemands</a></td><td>
Gets or sets flag indicating if action adapter should respect auto-start requests based on input demands.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IActionAdapter_RespectOutputDemands">RespectOutputDemands</a></td><td>
Gets or sets flag indicating if action adapter should respect auto-start requests based on output demands.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_Settings">Settings</a></td><td>
Gets settings <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> parsed when <a href="P_GSF_TimeSeries_Adapters_IAdapter_ConnectionString">ConnectionString</a> was assigned.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_IClientSubscription_SignalIndexCache">SignalIndexCache</a></td><td>
Gets the current signal index cache of this IClientSubscription.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_StartTimeConstraint">StartTimeConstraint</a></td><td>
Gets the start time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_IAdapter_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Status">Status</a></td><td>
Gets the current status details about object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_StopTimeConstraint">StopTimeConstraint</a></td><td>
Gets the stop time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_IAdapter_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_IClientSubscription_SubscriberID">SubscriberID</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> based subscriber ID of this IClientSubscription.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_SupportsTemporalProcessing">SupportsTemporalProcessing</a></td><td>
Gets the flag indicating if this adapter supports temporal processing.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_IClientSubscription_TemporalSessionStatus">TemporalSessionStatus</a></td><td>
Gets the status of the active temporal session, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_IClientSubscription_TimestampSize">TimestampSize</a></td><td>
Gets size of timestamp in bytes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_IClientSubscription_UseCompactMeasurementFormat">UseCompactMeasurementFormat</a></td><td>
Gets or sets flag that determines if the compact measurement format should be used in data packets of this IClientSubscription.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_IClientSubscription_UsePayloadCompression">UsePayloadCompression</a></td><td>
Gets or sets flag that determines if payload compression should be enabled in data packets of this IClientSubscription.</td></tr></table>&nbsp;
<a href="#iclientsubscription-interface">Back to Top</a>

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
<a href="#iclientsubscription-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_IClientSubscription_BufferBlockRetransmission">BufferBlockRetransmission</a></td><td>
Indicates that a buffer block needed to be retransmitted because it was previously sent, but no confirmation was received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IAdapter_ConfigurationChanged">ConfigurationChanged</a></td><td>
Event is raised when adapter is aware of a configuration change.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IActionAdapter_DiscardingMeasurements">DiscardingMeasurements</a></td><td>
This event is raised if there are any measurements being discarded during the sorting process.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ISupportLifecycle_Disposed">Disposed</a></td><td>
Raised after the source object has been properly disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeysUpdated">InputMeasurementKeysUpdated</a></td><td>
Event is raised when <a href="P_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeys">InputMeasurementKeys</a> are updated.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IActionAdapter_NewMeasurements">NewMeasurements</a></td><td>
Provides new measurements from action adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IAdapter_OutputMeasurementsUpdated">OutputMeasurementsUpdated</a></td><td>
Event is raised when <a href="P_GSF_TimeSeries_Adapters_IAdapter_OutputMeasurements">OutputMeasurements</a> are updated.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IAdapter_ProcessException">ProcessException</a></td><td>
Event is raised when there is an exception encountered while processing.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_IClientSubscription_ProcessingComplete">ProcessingComplete</a></td><td>
Indicates to the host that processing for an input adapter (via temporal session) has completed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IAdapter_StatusMessage">StatusMessage</a></td><td>
Provides status messages to consumer.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IActionAdapter_UnpublishedSamples">UnpublishedSamples</a></td><td>
This event is raised every five seconds allowing consumer to track current number of unpublished seconds of data in the queue.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>.)</td></tr></table>&nbsp;
<a href="#iclientsubscription-interface">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Transport_IClientSubscriptionExtensions_CreateTemporalSession">CreateTemporalSession</a></td><td>
Returns a new temporal <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> for a IClientSubscription.
 (Defined by <a href="T_GSF_TimeSeries_Transport_IClientSubscriptionExtensions">IClientSubscriptionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Transport_IClientSubscriptionExtensions_DisposeTemporalSession">DisposeTemporalSession</a></td><td>
Disposes a temporal <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> created using <a href="M_GSF_TimeSeries_Transport_IClientSubscriptionExtensions_CreateTemporalSession">CreateTemporalSession(IClientSubscription)</a>.
 (Defined by <a href="T_GSF_TimeSeries_Transport_IClientSubscriptionExtensions">IClientSubscriptionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapterExtensions_InputMeasurementKeys">InputMeasurementKeys</a></td><td>
Returns the <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> values of the <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> input measurements.
 (Defined by <a href="T_GSF_TimeSeries_Adapters_IAdapterExtensions">IAdapterExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapterExtensions_OutputMeasurementKeys">OutputMeasurementKeys</a></td><td>
Returns the <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> values of the <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> output measurements.
 (Defined by <a href="T_GSF_TimeSeries_Adapters_IAdapterExtensions">IAdapterExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_TimeSeries_Adapters_IAdapterExtensions_TemporalConstraintIsDefined">TemporalConstraintIsDefined</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> has a temporal constraint defined, i.e., either <a href="P_GSF_TimeSeries_Adapters_IAdapter_StartTimeConstraint">StartTimeConstraint</a> or <a href="P_GSF_TimeSeries_Adapters_IAdapter_StopTimeConstraint">StopTimeConstraint</a> is not set to its default value.
 (Defined by <a href="T_GSF_TimeSeries_Adapters_IAdapterExtensions">IAdapterExtensions</a>.)</td></tr></table>&nbsp;
<a href="#iclientsubscription-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
# DataPublisher Class
 

Represents a data publishing server that allows multiple connections for data subscriptions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">System.Collections.ObjectModel.Collection</a>(<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Collections_ListCollection_1">GSF.Collections.ListCollection</a>(<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">GSF.TimeSeries.Adapters.AdapterCollectionBase</a>(<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">GSF.TimeSeries.Adapters.ActionAdapterCollection</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.TimeSeries.Transport.DataPublisher<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Always)]
public class DataPublisher : <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>, 
	<a href="T_GSF_TimeSeries_Adapters_IOptimizedRoutingConsumer">IOptimizedRoutingConsumer</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Always)>
Public Class DataPublisher
	Inherits <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>
	Implements <a href="T_GSF_TimeSeries_Adapters_IOptimizedRoutingConsumer">IOptimizedRoutingConsumer</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Always)]
public ref class DataPublisher : public <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>, 
	<a href="T_GSF_TimeSeries_Adapters_IOptimizedRoutingConsumer">IOptimizedRoutingConsumer</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Always)>]
type DataPublisher =  
    class
        inherit <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>
        interface <a href="T_GSF_TimeSeries_Adapters_IOptimizedRoutingConsumer">IOptimizedRoutingConsumer</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.DataPublisher = function();

Type.createClass(
	'GSF.TimeSeries.Transport.DataPublisher',
	<a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">GSF.TimeSeries.Adapters.ActionAdapterCollection</a>,
	<a href="T_GSF_TimeSeries_Adapters_IOptimizedRoutingConsumer">GSF.TimeSeries.Adapters.IOptimizedRoutingConsumer</a>);
```

The DataPublisher type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher__ctor">DataPublisher</a></td><td>
Creates a new DataPublisher.</td></tr></table>&nbsp;
<a href="#datapublisher-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_AllowMetadataRefresh">AllowMetadataRefresh</a></td><td>
Gets or sets flag that indicates if this publisher will allow synchronized subscriptions when requested by subscribers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_AllowNaNValueFilter">AllowNaNValueFilter</a></td><td>
Gets or sets flag that indicates if this publisher will allow filtering of data which is not a number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_AllowPayloadCompression">AllowPayloadCompression</a></td><td>
Gets or sets flag that indicates if this publisher will allow payload compression when requested by subscribers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_AllowSynchronizedSubscription">AllowSynchronizedSubscription</a></td><td>
Gets or sets flag that indicates if this publisher will allow synchronized subscriptions when requested by subscribers.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_AutoInitialize">AutoInitialize</a></td><td>
Gets flag that determines if DataPublisher subscriptions are automatically initialized when they are added to the collection.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_AutoInitialize">AdapterCollectionBase(T).AutoInitialize</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_AutoStart">AutoStart</a></td><td>
Gets or sets flag indicating if adapter collection should automatically start items when <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_AutoInitialize">AutoInitialize</a> is `false`.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_AverageMeasurementsPerSecond">AverageMeasurementsPerSecond</a></td><td>
Gets the average value of the measurements per second calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_BufferBlockRetransmissions">BufferBlockRetransmissions</a></td><td>
Gets the total number of buffer block retransmissions on all subscriptions over the lifetime of the publisher.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_CacheMeasurementKeys">CacheMeasurementKeys</a></td><td>
Gets or sets the set of measurements which are cached by the data publisher to be published to subscribers immediately upon subscription.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_CipherKeyRotationPeriod">CipherKeyRotationPeriod</a></td><td>
Gets or sets the cipher key rotation period.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_ClientConnections">ClientConnections</a></td><td>
Gets dictionary of connected clients.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_CommandChannel">CommandChannel</a></td><td>
Gets or sets reference to <a href="T_GSF_Communication_TcpServer">TcpServer</a> command channel, attaching and/or detaching to events as needed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_CompressionStrength">CompressionStrength</a></td><td>
Gets or sets the compression strength value to use when compressing data for subscribers.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ConnectionString">ConnectionString</a></td><td>
Gets or sets key/value pair connection information specific to this <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ListCollection_1_Count">Count</a></td><td>
Gets the number of elements contained in the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_DataMember">DataMember</a></td><td>
Gets or sets specific data member (e.g., table name) in <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_DataSource">DataSource</a> used to <a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Initialize">Initialize()</a> this <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_DataSource">DataSource</a></td><td>
Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> based data source used to load each <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>. Updates to this property will cascade to all items in this <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_DataSource">AdapterCollectionBase(T).DataSource</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Enabled">Enabled</a></td><td>
Gets or sets enabled state of this <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_EncryptPayload">EncryptPayload</a></td><td>
Gets or sets flag that determines whether data sent over the data channel should be encrypted.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_ForceNaNValueFilter">ForceNaNValueFilter</a></td><td>
Gets or sets flag that indicates if this publisher will force filtering of data which is not a number.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ID">ID</a></td><td>
Gets or sets numeric ID associated with this <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_InitializationTimeout">InitializationTimeout</a></td><td>
Gets or sets the default adapter time that represents the maximum time system will wait during <a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Start">Start()</a> for initialization.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Initialized">Initialized</a></td><td>
Gets or sets flag indicating if the adapter collection has been initialized successfully.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_InputMeasurementKeys">InputMeasurementKeys</a></td><td>
Gets or sets primary keys of input measurements the <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a> expects, if any.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_InputSourceIDs">InputSourceIDs</a></td><td>
Gets or sets <a href="P_GSF_TimeSeries_MeasurementKey_Source">Source</a> values used to filter input measurement keys.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_IsConnected">IsConnected</a></td><td>
Gets flag indicating if publisher is connected and listening.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_IsReadOnly">IsReadOnly</a></td><td>
Gets a value indicating whether the <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a> is read-only.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ListCollection_1_Item">Item</a></td><td>
Gets or sets the element at the specified index.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Collections_ListCollection_1_Items">Items</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a> wrapper around the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_LifetimeAverageLatency">LifetimeAverageLatency</a></td><td>
Gets the average latency calculated over the full lifetime of the publisher.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_LifetimeMaximumLatency">LifetimeMaximumLatency</a></td><td>
Gets the maximum latency calculated over the full lifetime of the publisher.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_LifetimeMeasurements">LifetimeMeasurements</a></td><td>
Gets the total number of measurements processed through this data publisher over the lifetime of the publisher.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_LifetimeMinimumLatency">LifetimeMinimumLatency</a></td><td>
Gets the minimum latency calculated over the full lifetime of the publisher.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Log">Log</a></td><td>
Log messages generated by an adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_MaximumMeasurementsPerSecond">MaximumMeasurementsPerSecond</a></td><td>
Gets the maximum value of the measurements per second calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_MeasurementReportingInterval">MeasurementReportingInterval</a></td><td>
Gets or sets the measurement reporting interval.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_MetadataTables">MetadataTables</a></td><td>
Gets or sets semi-colon separated list of SQL select statements used to create data for meta-data exchange.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_MinimumMeasurementsPerSecond">MinimumMeasurementsPerSecond</a></td><td>
Gets the minimum value of the measurements per second calculation.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_MonitorTimerEnabled">MonitorTimerEnabled</a></td><td>
Gets or sets flag that determines if monitor timer should be used for monitoring processed measurement statistics for the <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_Name">Name</a></td><td>
Gets or sets the name of this DataPublisher.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Name">AdapterCollectionBase(T).Name</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OutputMeasurements">OutputMeasurements</a></td><td>
Gets or sets output measurements that the <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a> will produce, if any.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OutputSourceIDs">OutputSourceIDs</a></td><td>
Gets or sets <a href="P_GSF_TimeSeries_MeasurementKey_Source">Source</a> values used to filter output measurements.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ProcessedMeasurements">ProcessedMeasurements</a></td><td>
Gets the total number of measurements processed thus far by each <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> implementation in the <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ProcessingInterval">ProcessingInterval</a></td><td>
Gets or sets the desired processing interval, in milliseconds, for the adapter collection and applies this interval to each adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_RequestedInputMeasurementKeys">RequestedInputMeasurementKeys</a></td><td>
Gets or sets input measurement keys that are requested by other adapters based on what adapter says it can provide.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_RequestedOutputMeasurementKeys">RequestedOutputMeasurementKeys</a></td><td>
Gets or sets output measurement keys that are requested by other adapters based on what adapter says it can provide.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_RequireAuthentication">RequireAuthentication</a></td><td>
Gets or sets flag that determines if DataPublisher should require subscribers to authenticate before making data requests.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterCollection_RespectInputDemands">RespectInputDemands</a></td><td>
Gets or sets flag indicating if action adapter should respect auto-start requests based on input demands.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterCollection_RespectOutputDemands">RespectOutputDemands</a></td><td>
Gets or sets flag indicating if action adapter should respect auto-start requests based on output demands.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_RunTime">RunTime</a></td><td>
Gets the total amount of time, in seconds, that the adapter has been active.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_SecurityMode">SecurityMode</a></td><td>
Gets or sets the security mode of the DataPublisher's command channel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Settings">Settings</a></td><td>
Gets settings <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> parsed when <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ConnectionString">ConnectionString</a> was assigned.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_SharedDatabase">SharedDatabase</a></td><td>
Gets or sets flag that indicates whether this publisher is publishing data that this node subscribed to from another node in a shared database.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_StartTime">StartTime</a></td><td>
Gets the UTC time this <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a> was started.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_StartTimeConstraint">StartTimeConstraint</a></td><td>
Gets the start time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_Status">Status</a></td><td>
Gets the status of this DataPublisher.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_ActionAdapterCollection_Status">ActionAdapterCollection.Status</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_StopTime">StopTime</a></td><td>
Gets the UTC time this <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a> was stopped.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_StopTimeConstraint">StopTimeConstraint</a></td><td>
Gets the stop time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_SupportsTemporalProcessing">SupportsTemporalProcessing</a></td><td>
Gets the flag indicating if this adapter collection supports temporal processing.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_TotalBytesSent">TotalBytesSent</a></td><td>
Gets the total number of bytes sent to clients of this data publisher.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_UseBaseTimeOffsets">UseBaseTimeOffsets</a></td><td>
Gets or sets flag that determines whether to use base time offsets to decrease the size of compact measurements.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataPublisher_UseZeroMQChannel">UseZeroMQChannel</a></td><td>
Gets or sets flag that determines if ZeroMQ should be used for command channel communications.</td></tr></table>&nbsp;
<a href="#datapublisher-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Add">Add</a></td><td>
Adds an item to the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_AquireMetadata">AquireMetadata</a></td><td>
Gets meta-data to return to <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Clear">Clear</a></td><td>
Removes all items from the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ClearItems">ClearItems</a></td><td>
Removes all elements from the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Contains">Contains</a></td><td>
Determines whether the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> contains a specific value.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_CopyTo">CopyTo</a></td><td>
Copies the elements of the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> to an <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>, starting at a particular <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> index.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a> object.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the DataPublisher object and optionally releases the managed resources.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Dispose_1">AdapterCollectionBase(T).Dispose(Boolean)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterCollection_DisposeItem">DisposeItem</a></td><td>
Unwires events and disposes of <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a> implementation.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_EnumerateClients">EnumerateClients</a></td><td>
Enumerates connected clients.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_EnumerateTemporalClients">EnumerateTemporalClients</a></td><td>
Enumerates connected clients with active temporal sessions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the DataPublisher object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Finalize">AdapterCollectionBase(T).Finalize()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_GetClientEncoding">GetClientEncoding</a></td><td>
Gets the text encoding associated with a particular client.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_GetLocalCertificate">GetLocalCertificate</a></td><td>
Gets the local certificate currently in use by the data publisher.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_GetShortStatus">GetShortStatus</a></td><td>
Gets a short one-line status of this DataPublisher.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_GetShortStatus">AdapterCollectionBase(T).GetShortStatus(Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_GetSubscriberInfo">GetSubscriberInfo</a></td><td>
Gets subscriber information for specified client connection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_GetSubscriberStatus">GetSubscriberStatus</a></td><td>
Gets subscriber status for specified subscriber ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_GetTemporalStatus">GetTemporalStatus</a></td><td>
Gets temporal status for a specified client connection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_HandleUserCommand">HandleUserCommand</a></td><td>
Handles custom commands defined by the user of the publisher API.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_ImportCertificate">ImportCertificate</a></td><td>
Imports a certificate to the trusted certificates path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_IndexOf">IndexOf</a></td><td>
Determines the index of a specific item in the <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_Initialize">Initialize</a></td><td>
Initializes DataPublisher.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_ActionAdapterCollection_Initialize">ActionAdapterCollection.Initialize()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterCollection_InitializeItem">InitializeItem</a></td><td>
Wires events and initializes new <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a> implementation.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Insert">Insert</a></td><td>
Inserts an item to the <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a> at the specified index.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_InsertItem">InsertItem</a></td><td>
Inserts an element into the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a> the specified index.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_OnClientConnected">OnClientConnected</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataPublisher_ClientConnected">ClientConnected</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OnConfigurationChanged">OnConfigurationChanged</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ConfigurationChanged">ConfigurationChanged</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterCollection_OnDiscardingMeasurements">OnDiscardingMeasurements</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_ActionAdapterCollection_DiscardingMeasurements">DiscardingMeasurements</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OnInputMeasurementKeysUpdated">OnInputMeasurementKeysUpdated</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_InputMeasurementKeysUpdated">InputMeasurementKeysUpdated</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterCollection_OnNewMeasurements">OnNewMeasurements</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_ActionAdapterCollection_NewMeasurements">NewMeasurements</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OnOutputMeasurementsUpdated">OnOutputMeasurementsUpdated</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OutputMeasurementsUpdated">OutputMeasurementsUpdated</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OnProcessException_1">OnProcessException(Exception)</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ProcessException">ProcessException</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OnProcessException">OnProcessException(MessageLevel, Exception, String, MessageFlags)</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ProcessException">ProcessException</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_OnProcessingComplete">OnProcessingComplete</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataPublisher_ProcessingComplete">ProcessingComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterCollection_OnRequestTemporalSupport">OnRequestTemporalSupport</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_ActionAdapterCollection_RequestTemporalSupport">RequestTemporalSupport</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OnStatusMessage_1">OnStatusMessage(String)</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_StatusMessage">StatusMessage</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OnStatusMessage_2">OnStatusMessage(String, Object[])</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_StatusMessage">StatusMessage</a> event with a formatted status message.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OnStatusMessage">OnStatusMessage(MessageLevel, String, String, MessageFlags)</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_StatusMessage">StatusMessage</a> event and sends this data to the <a href="T_GSF_Diagnostics_Logger">Logger</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterCollection_OnUnpublishedSamples">OnUnpublishedSamples</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_ActionAdapterCollection_UnpublishedSamples">UnpublishedSamples</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_QueueMeasurementsForProcessing">QueueMeasurementsForProcessing</a></td><td>
Queues a collection of measurements for processing to each <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a> connected to this DataPublisher.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_ActionAdapterCollection_QueueMeasurementsForProcessing">ActionAdapterCollection.QueueMeasurementsForProcessing(IEnumerable(IMeasurement))</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Remove">Remove</a></td><td>
Removes the first occurrence of a specific object from the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_RemoveAt">RemoveAt</a></td><td>
Removes the element at the specified index of the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_RemoveItem">RemoveItem</a></td><td>
Removes the element at the specified index of the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_ResetLifetimeCounters">ResetLifetimeCounters</a></td><td>
Resets the counters for the lifetime statistics without interrupting the adapter's operations.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ResetStatistics">ResetStatistics</a></td><td>
Resets the statistics of this collection.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_RotateCipherKeys">RotateCipherKeys</a></td><td>
Rotates cipher keys for specified client connection.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_SendClientResponse">SendClientResponse(Guid, ServerResponse, ServerCommand)</a></td><td>
Sends response back to specified client.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_SendClientResponse_1">SendClientResponse(Guid, ServerResponse, ServerCommand, Byte[])</a></td><td>
Sends response back to specified client with attached data.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_SendClientResponse_2">SendClientResponse(Guid, ServerResponse, ServerCommand, String)</a></td><td>
Sends response back to specified client with a message.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_SendClientResponse_3">SendClientResponse(Guid, ServerResponse, ServerCommand, String, Object[])</a></td><td>
Sends response back to specified client with a formatted message.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_SendDataStartTime">SendDataStartTime</a></td><td>
Sends the start time of the first measurement in a connection transmission.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_SendNotification">SendNotification</a></td><td>
Sends a notification to all subscribers.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_SetItem">SetItem</a></td><td>
Assigns a new element to the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a> at the specified index.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_SetTemporalConstraint">SetTemporalConstraint</a></td><td>
Defines a temporal processing constraint for the adapter collection and applies this constraint to each adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_Start">Start</a></td><td>
Establish DataPublisher and start listening for client connections.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Start">AdapterCollectionBase(T).Start()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_Stop">Stop</a></td><td>
Terminate DataPublisher and stop listening for client connections.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Stop">AdapterCollectionBase(T).Stop()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_TryCreateAdapter">TryCreateAdapter</a></td><td>
Attempts to create an <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> from the specified <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_TryGetAdapter__1">TryGetAdapter(TValue)</a></td><td>
Attempts to get the adapter with the specified *value* given *testItem* function.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_TryGetAdapterByID">TryGetAdapterByID</a></td><td>
Attempts to get the adapter with the specified *id*.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_TryGetAdapterByName">TryGetAdapterByName</a></td><td>
Attempts to get the adapter with the specified *name*.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_TryInitializeAdapterByID">TryInitializeAdapterByID</a></td><td>
Attempts to initialize (or reinitialize) an individual <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> based on its ID.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_UpdateLatencyStatistics">UpdateLatencyStatistics</a></td><td>
Updates latency statistics based on the collection of latencies passed into the method.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_UpdateLatestMeasurementCache">UpdateLatestMeasurementCache</a></td><td>
Updates the latest measurement cache when the set of cached measurements may have changed.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_UpdateRights">UpdateRights</a></td><td>
Updates each subscription's inputs based on possible updates to that subscriber's rights.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataPublisher_UpdateSignalIndexCache">UpdateSignalIndexCache</a></td><td>
Updates signal index cache based on input measurement keys.</td></tr></table>&nbsp;
<a href="#datapublisher-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataPublisher_ClientConnected">ClientConnected</a></td><td>
Indicates that a new client has connected to the publisher.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ConfigurationChanged">ConfigurationChanged</a></td><td>
Event is raised when adapter is aware of a configuration change.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_ActionAdapterCollection_DiscardingMeasurements">DiscardingMeasurements</a></td><td>
This event is raised if there are any measurements being discarded during the sorting process.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_Disposed">Disposed</a></td><td>
Event is raised when this <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a> is disposed or an <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> in the collection is disposed.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_InputMeasurementKeysUpdated">InputMeasurementKeysUpdated</a></td><td>
Event is raised when <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_InputMeasurementKeys">InputMeasurementKeys</a> are updated.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_ActionAdapterCollection_NewMeasurements">NewMeasurements</a></td><td>
This event will be raised when there are new measurements available from the action adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OutputMeasurementsUpdated">OutputMeasurementsUpdated</a></td><td>
Event is raised when <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_OutputMeasurements">OutputMeasurements</a> are updated.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_ProcessException">ProcessException</a></td><td>
Event is raised when there is an exception encountered while processing.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataPublisher_ProcessingComplete">ProcessingComplete</a></td><td>
Indicates to the host that processing for an input adapter (via temporal session) has completed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_ActionAdapterCollection_RequestTemporalSupport">RequestTemporalSupport</a></td><td>
Event is raised when temporal support is requested.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_StatusMessage">StatusMessage</a></td><td>
Provides status messages to consumer.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_ActionAdapterCollection_UnpublishedSamples">UnpublishedSamples</a></td><td>
This event is raised every five seconds allowing consumer to track current number of unpublished seconds of data in the queue.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_ActionAdapterCollection">ActionAdapterCollection</a>.)</td></tr></table>&nbsp;
<a href="#datapublisher-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_ClientResponseHeaderSize">ClientResponseHeaderSize</a></td><td>
Size of client response header in bytes.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultAllowMetadataRefresh">DefaultAllowMetadataRefresh</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_AllowMetadataRefresh">AllowMetadataRefresh</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultAllowNaNValueFilter">DefaultAllowNaNValueFilter</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_AllowNaNValueFilter">AllowNaNValueFilter</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultAllowPayloadCompression">DefaultAllowPayloadCompression</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_AllowPayloadCompression">AllowPayloadCompression</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultAllowSynchronizedSubscription">DefaultAllowSynchronizedSubscription</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_AllowSynchronizedSubscription">AllowSynchronizedSubscription</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultCipherKeyRotationPeriod">DefaultCipherKeyRotationPeriod</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_CipherKeyRotationPeriod">CipherKeyRotationPeriod</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultCompressionStrength">DefaultCompressionStrength</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_CompressionStrength">CompressionStrength</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultEncryptPayload">DefaultEncryptPayload</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_EncryptPayload">EncryptPayload</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultForceNaNValueFilter">DefaultForceNaNValueFilter</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_ForceNaNValueFilter">ForceNaNValueFilter</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultMetadataTables">DefaultMetadataTables</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_MetadataTables">MetadataTables</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultRequireAuthentication">DefaultRequireAuthentication</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_RequireAuthentication">RequireAuthentication</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultSecurityMode">DefaultSecurityMode</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_SecurityMode">SecurityMode</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultSharedDatabase">DefaultSharedDatabase</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_SharedDatabase">SharedDatabase</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_DefaultUseBaseTimeOffsets">DefaultUseBaseTimeOffsets</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataPublisher_UseBaseTimeOffsets">UseBaseTimeOffsets</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataPublisher_MaxPacketSize">MaxPacketSize</a></td><td>
Maximum packet size before software fragmentation of payload.</td></tr></table>&nbsp;
<a href="#datapublisher-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#datapublisher-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
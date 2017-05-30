# DataSubscriber Class
 

Represents a data subscribing client that will connect to a data publisher for a data subscription.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Adapters_AdapterBase">GSF.TimeSeries.Adapters.AdapterBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">GSF.TimeSeries.Adapters.InputAdapterBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.TimeSeries.Transport.DataSubscriber<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)]
public class DataSubscriber : <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>
Public Class DataSubscriber
	Inherits <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Advanced)]
public ref class DataSubscriber : public <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>]
type DataSubscriber =  
    class
        inherit <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.DataSubscriber = function();

Type.createClass(
	'GSF.TimeSeries.Transport.DataSubscriber',
	<a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">GSF.TimeSeries.Adapters.InputAdapterBase</a>);
```

The DataSubscriber type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber__ctor">DataSubscriber</a></td><td>
Creates a new DataSubscriber.</td></tr></table>&nbsp;
<a href="#datasubscriber-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_AllowedParsingExceptions">AllowedParsingExceptions</a></td><td>
Gets or sets number of parsing exceptions allowed during <a href="P_GSF_TimeSeries_Transport_DataSubscriber_ParsingExceptionWindow">ParsingExceptionWindow</a> before connection is reset.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_Authenticated">Authenticated</a></td><td>
Gets flag that determines if this DataSubscriber has successfully authenticated with the <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_AutoConnect">AutoConnect</a></td><td>
Gets or sets flag that determines if DataSubscriber should attempt to auto-connection to <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a> using defined connection settings.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_AutoStart">AutoStart</a></td><td>
Gets or sets flag indicating if adapter should automatically start or otherwise connect on demand.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_AutoSynchronizeMetadata">AutoSynchronizeMetadata</a></td><td>
Gets or sets flag that determines if DataSubscriber should automatically request meta-data synchronization and synchronize publisher meta-data with its own database configuration.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_AverageMeasurementsPerSecond">AverageMeasurementsPerSecond</a></td><td>
Gets the average value of the measurements per second calculation.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_CommandChannel">CommandChannel</a></td><td>
Gets or sets reference to <a href="T_GSF_Communication_TcpClient">TcpClient</a> command channel, attaching and/or detaching to events as needed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_CompressionModes">CompressionModes</a></td><td>
Gets or sets the <a href="P_GSF_TimeSeries_Transport_DataSubscriber_CompressionModes">CompressionModes</a> used by the subscriber and publisher.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_CompressMetadata">CompressMetadata</a></td><td>
Gets or sets the operational mode flag to compress meta-data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_CompressPayload">CompressPayload</a></td><td>
Gets or sets the operational mode flag to compress data payloads.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_CompressSignalIndexCache">CompressSignalIndexCache</a></td><td>
Gets or sets the operational mode flag to compress the signal index cache.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Adapters_InputAdapterBase_ConnectionAttemptInterval">ConnectionAttemptInterval</a></td><td>
Gets or sets the connection attempt interval, in milliseconds, for the data input source.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_ConnectionInfo">ConnectionInfo</a></td><td>
Gets connection info for adapter, if any.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_AdapterBase_ConnectionInfo">AdapterBase.ConnectionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_ConnectionString">ConnectionString</a></td><td>
Gets or sets key/value pair connection information specific to this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_DataChannel">DataChannel</a></td><td>
Gets or sets reference to <a href="T_GSF_Communication_UdpClient">UdpClient</a> data channel, attaching and/or detaching to events as needed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_DataLossInterval">DataLossInterval</a></td><td>
Gets or sets data loss monitoring interval, in seconds. Set to zero to disable monitoring.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_DataSource">DataSource</a></td><td>
Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> based data source available to this DataSubscriber.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_AdapterBase_DataSource">AdapterBase.DataSource</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Adapters_InputAdapterBase_EnableConnectionErrors">EnableConnectionErrors</a></td><td>
When false, connection errors do not get logged through OnProcessException. When true, connection errors will be logged normally.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_Enabled">Enabled</a></td><td>
Gets or sets enabled state of this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_Encoding">Encoding</a></td><td>
Gets the character encoding defined by the <a href="P_GSF_TimeSeries_Transport_DataSubscriber_OperationalEncoding">OperationalEncoding</a> of the communications stream.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_ID">ID</a></td><td>
Gets or sets numeric ID associated with this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_InitializationTimeout">InitializationTimeout</a></td><td>
Gets or sets maximum time system will wait during <a href="M_GSF_TimeSeries_Adapters_AdapterBase_Start">Start()</a> for initialization.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_Initialized">Initialized</a></td><td>
Gets or sets flag indicating if the adapter has been initialized successfully.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_InputAdapterBase_InputMeasurementKeys">InputMeasurementKeys</a></td><td>
Gets or sets primary keys of input measurements the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> expects, if any.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_InputAdapterBase_IsConnected">IsConnected</a></td><td>
Gets flag that determines if <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a> is connected.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_LifetimeAverageLatency">LifetimeAverageLatency</a></td><td>
Gets the average latency calculated over the full lifetime of the subscriber.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_LifetimeMaximumLatency">LifetimeMaximumLatency</a></td><td>
Gets the maximum latency calculated over the full lifetime of the subscriber.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_LifetimeMeasurements">LifetimeMeasurements</a></td><td>
Gets the total number of measurements processed through this data publisher over the lifetime of the subscriber.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_LifetimeMinimumLatency">LifetimeMinimumLatency</a></td><td>
Gets the minimum latency calculated over the full lifetime of the subscriber.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_Log">Log</a></td><td>
Log messages generated by an adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_LoggingPath">LoggingPath</a></td><td>
Gets or sets logging path to be used to be runtime and outage logs of the subscriber which are required for automated data recovery.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_MaximumMeasurementsPerSecond">MaximumMeasurementsPerSecond</a></td><td>
Gets the maximum value of the measurements per second calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_MeasurementReportingInterval">MeasurementReportingInterval</a></td><td>
Gets or sets the measurement reporting interval.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Code example](media/CodeExample.png "Code example")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_MetadataFilters">MetadataFilters</a></td><td>
Gets or sets requested meta-data filter expressions to be applied by <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a> before meta-data is sent.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_MetadataSynchronizationTimeout">MetadataSynchronizationTimeout</a></td><td>
Gets or sets the timeout used when executing database queries during meta-data synchronization.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_MinimumMeasurementsPerSecond">MinimumMeasurementsPerSecond</a></td><td>
Gets the minimum value of the measurements per second calculation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_Name">Name</a></td><td>
Gets or sets the name of this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_OperationalEncoding">OperationalEncoding</a></td><td>
Gets or sets the <a href="P_GSF_TimeSeries_Transport_DataSubscriber_OperationalEncoding">OperationalEncoding</a> used by the subscriber and publisher.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_OperationalModes">OperationalModes</a></td><td>
Gets or sets a set of flags that define ways in which the subscriber and publisher communicate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_OutputMeasurements">OutputMeasurements</a></td><td>
Gets or sets output measurements that the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> will produce, if any.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_AdapterBase_OutputMeasurements">AdapterBase.OutputMeasurements</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_InputAdapterBase_OutputSourceIDs">OutputSourceIDs</a></td><td>
Gets or sets <a href="P_GSF_TimeSeries_MeasurementKey_Source">Source</a> values used to filter output measurements.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_ParsingExceptionWindow">ParsingExceptionWindow</a></td><td>
Gets or sets time duration, in <a href="T_GSF_Ticks">Ticks</a>, to monitor parsing exceptions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_ProcessedMeasurements">ProcessedMeasurements</a></td><td>
Gets the total number of measurements handled thus far by the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_ProcessingInterval">ProcessingInterval</a></td><td>
Gets or sets the desired processing interval, in milliseconds, for the adapter.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_AdapterBase_ProcessingInterval">AdapterBase.ProcessingInterval</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_RealTime">RealTime</a></td><td>
Gets real-time as determined by either the local clock or the latest measurement received.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_ReceiveExternalMetadata">ReceiveExternalMetadata</a></td><td>
Gets or sets the operational mode flag to receive external meta-data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_ReceiveInternalMetadata">ReceiveInternalMetadata</a></td><td>
Gets or sets the operational mode flag to receive internal meta-data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_InputAdapterBase_RequestedOutputMeasurementKeys">RequestedOutputMeasurementKeys</a></td><td>
Gets or sets output measurement keys that are requested by other adapters based on what adapter says it can provide.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_RequireAuthentication">RequireAuthentication</a></td><td>
Gets or sets flag that determines if <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a> requires subscribers to authenticate before making data requests.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_RunTime">RunTime</a></td><td>
Gets the total amount of time, in seconds, that the adapter has been active.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_SecurityMode">SecurityMode</a></td><td>
Gets or sets the security mode used for communications over the command channel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_Settings">Settings</a></td><td>
Gets settings <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> parsed when <a href="P_GSF_TimeSeries_Adapters_AdapterBase_ConnectionString">ConnectionString</a> was assigned.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_StartTime">StartTime</a></td><td>
Gets the UTC time this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> was started.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_StartTimeConstraint">StartTimeConstraint</a></td><td>
Gets the start time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_AdapterBase_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_Status">Status</a></td><td>
Gets the status of this DataSubscriber.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_InputAdapterBase_Status">InputAdapterBase.Status</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_StopTime">StopTime</a></td><td>
Gets the UTC time this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> was stopped.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_StopTimeConstraint">StopTimeConstraint</a></td><td>
Gets the stop time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_AdapterBase_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_SupportsTemporalProcessing">SupportsTemporalProcessing</a></td><td>
Gets the flag indicating if this adapter supports temporal processing.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_AdapterBase_SupportsTemporalProcessing">AdapterBase.SupportsTemporalProcessing</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_TotalBytesReceived">TotalBytesReceived</a></td><td>
Gets total data packet bytes received during this session.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_UseAsyncConnect">UseAsyncConnect</a></td><td>
Gets a flag that determines if this DataSubscriber uses an asynchronous connection.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_InputAdapterBase_UseAsyncConnect">InputAdapterBase.UseAsyncConnect</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_UseCommonSerializationFormat">UseCommonSerializationFormat</a></td><td>
Gets or sets the operational mode flag to use the common serialization format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_UseLocalClockAsRealTime">UseLocalClockAsRealTime</a></td><td>
Gets or sets flag that determines whether to use the local clock when calculating statistics.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_UseMillisecondResolution">UseMillisecondResolution</a></td><td> **Obsolete. **
Gets or sets flag that informs publisher if base time-offsets can use millisecond resolution to conserve bandwidth.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_UseTransactionForMetadata">UseTransactionForMetadata</a></td><td>
Gets or sets flag that determines if meta-data synchronization should be performed within a transaction.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_UseZeroMQChannel">UseZeroMQChannel</a></td><td>
Gets or sets flag that determines if ZeroMQ should be used for command channel communications.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_Version">Version</a></td><td>
Gets the version number of the protocol in use by this subscriber.</td></tr></table>&nbsp;
<a href="#datasubscriber-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_AttemptConnection">AttemptConnection</a></td><td>
Attempts to connect to this DataSubscriber.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_AttemptConnection">InputAdapterBase.AttemptConnection()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_AttemptDisconnection">AttemptDisconnection</a></td><td>
Attempts to disconnect from this DataSubscriber.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_AttemptDisconnection">InputAdapterBase.AttemptDisconnection()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_Authenticate">Authenticate</a></td><td>
Authenticates subscriber to a data publisher.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> object.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the DataSubscriber object and optionally releases the managed resources.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_InputAdapterBase_Dispose">InputAdapterBase.Dispose(Boolean)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_DisposeLocalConcentrator">DisposeLocalConcentrator</a></td><td>
Disposes of any previously defined local concentrator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_DumpOutageLog">DumpOutageLog</a></td><td>
Displays the contents of the outage log.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_GetAuthorizedSignalIDs">GetAuthorizedSignalIDs</a></td><td>
Returns the measurements signal IDs that were authorized after the last successful subscription request.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_GetDataGapRecoverySubscriptionStatus">GetDataGapRecoverySubscriptionStatus</a></td><td>
Gets the status of the temporal DataSubscriber used by the data gap recovery module.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_GetLoggingPath">GetLoggingPath</a></td><td>
Gets file path for any defined logging path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_GetShortStatus">GetShortStatus</a></td><td>
Gets a short one-line status of this DataSubscriber.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterBase_GetShortStatus">AdapterBase.GetShortStatus(Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_GetUnauthorizedSignalIDs">GetUnauthorizedSignalIDs</a></td><td>
Returns the measurements signal IDs that were unauthorized after the last successful subscription request.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_IncrementProcessedMeasurements">IncrementProcessedMeasurements</a></td><td>
Safely increments the total processed measurements.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_Initialize">Initialize</a></td><td>
Initializes DataSubscriber.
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
<a href="#datasubscriber-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterBase_ConfigurationChanged">ConfigurationChanged</a></td><td>
Event is raised when adapter is aware of a configuration change.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataSubscriber_ConnectionAuthenticated">ConnectionAuthenticated</a></td><td>
Occurs when client connection to the data publication server has successfully authenticated.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataSubscriber_ConnectionEstablished">ConnectionEstablished</a></td><td>
Occurs when client connection to the data publication server is established.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataSubscriber_ConnectionTerminated">ConnectionTerminated</a></td><td>
Occurs when client connection to the data publication server is terminated.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataSubscriber_DataStartTime">DataStartTime</a></td><td>
Occurs when first measurement is transmitted by data publication server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterBase_Disposed">Disposed</a></td><td>
Event is raised when <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> is disposed.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataSubscriber_ExceededParsingExceptionThreshold">ExceededParsingExceptionThreshold</a></td><td>
Occurs when number of parsing exceptions exceed <a href="P_GSF_TimeSeries_Transport_DataSubscriber_AllowedParsingExceptions">AllowedParsingExceptions</a> during <a href="P_GSF_TimeSeries_Transport_DataSubscriber_ParsingExceptionWindow">ParsingExceptionWindow</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterBase_InputMeasurementKeysUpdated">InputMeasurementKeysUpdated</a></td><td>
Event is raised when <a href="P_GSF_TimeSeries_Adapters_AdapterBase_InputMeasurementKeys">InputMeasurementKeys</a> are updated.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataSubscriber_MetaDataReceived">MetaDataReceived</a></td><td>
Occurs when client receives requested meta-data transmitted by data publication server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_InputAdapterBase_NewMeasurements">NewMeasurements</a></td><td>
Provides new measurements from input adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_InputAdapterBase">InputAdapterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataSubscriber_NotificationReceived">NotificationReceived</a></td><td>
Occurs when a notification has been received from the <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterBase_OutputMeasurementsUpdated">OutputMeasurementsUpdated</a></td><td>
Event is raised when <a href="P_GSF_TimeSeries_Adapters_AdapterBase_OutputMeasurements">OutputMeasurements</a> are updated.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterBase_ProcessException">ProcessException</a></td><td>
Event is raised when there is an exception encountered while processing.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataSubscriber_ProcessingComplete">ProcessingComplete</a></td><td>
Indicates that processing for an input adapter (via temporal session) has completed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataSubscriber_ReceivedServerResponse">ReceivedServerResponse</a></td><td>
Occurs when client receives response from the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataSubscriber_ReceivedUserCommandResponse">ReceivedUserCommandResponse</a></td><td>
Occurs when client receives message from the server in response to a user command.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataSubscriber_ServerConfigurationChanged">ServerConfigurationChanged</a></td><td>
Occurs when the server has sent a notification that its configuration has changed, this can allow subscriber to request updated meta-data if desired.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterBase_StatusMessage">StatusMessage</a></td><td>
Provides status messages to consumer.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr></table>&nbsp;
<a href="#datasubscriber-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataSubscriber_DefaultAllowedParsingExceptions">DefaultAllowedParsingExceptions</a></td><td>
Specifies the default value for the <a href="P_GSF_TimeSeries_Transport_DataSubscriber_AllowedParsingExceptions">AllowedParsingExceptions</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataSubscriber_DefaultLoggingPath">DefaultLoggingPath</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataSubscriber_LoggingPath">LoggingPath</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataSubscriber_DefaultMetadataSynchronizationTimeout">DefaultMetadataSynchronizationTimeout</a></td><td>
Defines the default value for the <a href="P_GSF_TimeSeries_Transport_DataSubscriber_MetadataSynchronizationTimeout">MetadataSynchronizationTimeout</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataSubscriber_DefaultOperationalModes">DefaultOperationalModes</a></td><td>
Defines default value for <a href="P_GSF_TimeSeries_Transport_DataSubscriber_OperationalModes">OperationalModes</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataSubscriber_DefaultParsingExceptionWindow">DefaultParsingExceptionWindow</a></td><td>
Specifies the default value for the <a href="P_GSF_TimeSeries_Transport_DataSubscriber_ParsingExceptionWindow">ParsingExceptionWindow</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataSubscriber_DefaultUseTransactionForMetadata">DefaultUseTransactionForMetadata</a></td><td>
Defines the default value for the <a href="P_GSF_TimeSeries_Transport_DataSubscriber_UseTransactionForMetadata">UseTransactionForMetadata</a> property.</td></tr></table>&nbsp;
<a href="#datasubscriber-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#datasubscriber-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
# OutputAdapterBase Class
 

Represents the base class for any outgoing data stream.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Adapters_AdapterBase">GSF.TimeSeries.Adapters.AdapterBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.TimeSeries.Adapters.OutputAdapterBase<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class OutputAdapterBase : <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>, 
	<a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>, <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**VB**<br />
``` VB
Public MustInherit Class OutputAdapterBase
	Inherits <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>
	Implements <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>, <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**C++**<br />
``` C++
public ref class OutputAdapterBase abstract : public <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>, 
	<a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>, <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type OutputAdapterBase =  
    class
        inherit <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>
        interface <a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">IOutputAdapter</a>
        interface <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Adapters.OutputAdapterBase = function();

Type.createClass(
	'GSF.TimeSeries.Adapters.OutputAdapterBase',
	<a href="T_GSF_TimeSeries_Adapters_AdapterBase">GSF.TimeSeries.Adapters.AdapterBase</a>,
	<a href="T_GSF_TimeSeries_Adapters_IOutputAdapter">GSF.TimeSeries.Adapters.IOutputAdapter</a>,
	<a href="T_GSF_TimeSeries_Adapters_IAdapter">GSF.TimeSeries.Adapters.IAdapter</a>,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>);
```

The OutputAdapterBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase__ctor">OutputAdapterBase</a></td><td>
Constructs a new instance of the OutputAdapterBase.</td></tr></table>&nbsp;
<a href="#outputadapterbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_AutoStart">AutoStart</a></td><td>
Gets or sets flag indicating if adapter should automatically start or otherwise connect on demand.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_ConnectionAttemptInterval">ConnectionAttemptInterval</a></td><td>
Gets or sets the connection attempt interval, in milliseconds, for the data output adapter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_ConnectionInfo">ConnectionInfo</a></td><td>
Gets connection info for adapter, if any.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_ConnectionString">ConnectionString</a></td><td>
Gets or sets key/value pair connection information specific to this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_DataSource">DataSource</a></td><td>
Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> based data source available to this OutputAdapterBase.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_AdapterBase_DataSource">AdapterBase.DataSource</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_Enabled">Enabled</a></td><td>
Gets or sets enabled state of this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_ID">ID</a></td><td>
Gets or sets numeric ID associated with this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_InitializationTimeout">InitializationTimeout</a></td><td>
Gets or sets maximum time system will wait during <a href="M_GSF_TimeSeries_Adapters_AdapterBase_Start">Start()</a> for initialization.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_Initialized">Initialized</a></td><td>
Gets or sets flag indicating if the adapter has been initialized successfully.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_InputMeasurementKeys">InputMeasurementKeys</a></td><td>
Gets or sets primary keys of input measurements the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> expects, if any.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_InputSourceIDs">InputSourceIDs</a></td><td>
Gets or sets <a href="P_GSF_TimeSeries_MeasurementKey_Source">Source</a> values used to filter input measurements.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_InternalProcessQueue">InternalProcessQueue</a></td><td>
Allows derived class access to internal processing queue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_Log">Log</a></td><td>
Log messages generated by an adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_MeasurementReportingInterval">MeasurementReportingInterval</a></td><td>
Gets or sets the measurement reporting interval.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_MetadataRefreshOperation">MetadataRefreshOperation</a></td><td>
Gets the operation that calls <a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_ExecuteMetadataRefresh">ExecuteMetadataRefresh()</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_Name">Name</a></td><td>
Gets or sets the name of this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_OutputIsForArchive">OutputIsForArchive</a></td><td>
Gets the flag that determines if measurements sent to this OutputAdapterBase are destined for archival.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_OutputMeasurements">OutputMeasurements</a></td><td>
Gets or sets output measurements that the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> will produce, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_ProcessedMeasurements">ProcessedMeasurements</a></td><td>
Gets the total number of measurements handled thus far by the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_ProcessingInterval">ProcessingInterval</a></td><td>
Gets or sets the desired processing interval, in milliseconds, for the output adapter.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_AdapterBase_ProcessingInterval">AdapterBase.ProcessingInterval</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_RequestedInputMeasurementKeys">RequestedInputMeasurementKeys</a></td><td>
Gets or sets input measurement keys that are requested by other adapters based on what adapter says it can provide.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_RequeueOnException">RequeueOnException</a></td><td>
Gets or sets whether or not to automatically place measurements back into the processing queue if an exception occurs while processing. Defaults to false.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_RunTime">RunTime</a></td><td>
Gets the total amount of time, in seconds, that the adapter has been active.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_Settings">Settings</a></td><td>
Gets settings <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> parsed when <a href="P_GSF_TimeSeries_Adapters_AdapterBase_ConnectionString">ConnectionString</a> was assigned.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_StartTime">StartTime</a></td><td>
Gets the UTC time this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> was started.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_StartTimeConstraint">StartTimeConstraint</a></td><td>
Gets the start time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_AdapterBase_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_Status">Status</a></td><td>
Returns the detailed status of the data input source. Derived classes should extend status with implementation specific information.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_AdapterBase_Status">AdapterBase.Status</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_StopTime">StopTime</a></td><td>
Gets the UTC time this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> was stopped.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_AdapterBase_StopTimeConstraint">StopTimeConstraint</a></td><td>
Gets the stop time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_AdapterBase_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_SupportsTemporalProcessing">SupportsTemporalProcessing</a></td><td>
Gets the flag indicating if this OutputAdapterBase implementation supports temporal processing.
 (Overrides <a href="P_GSF_TimeSeries_Adapters_AdapterBase_SupportsTemporalProcessing">AdapterBase.SupportsTemporalProcessing</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Adapters_OutputAdapterBase_UseAsyncConnect">UseAsyncConnect</a></td><td>
Gets flag that determines if the data output stream connects asynchronously.</td></tr></table>&nbsp;
<a href="#outputadapterbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_AttemptConnection">AttemptConnection</a></td><td>
Attempts to connect to data output stream.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_AttemptDisconnection">AttemptDisconnection</a></td><td>
Attempts to disconnect from data output stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> object.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the OutputAdapterBase object and optionally releases the managed resources.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterBase_Dispose_1">AdapterBase.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_ExecuteMetadataRefresh">ExecuteMetadataRefresh</a></td><td>
Executes the metadata refresh in a synchronous fashion.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_Flush">Flush</a></td><td>
Blocks the current thread, if the OutputAdapterBase is connected, until all items in OutputAdapterBase queue are processed, and then stops processing.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_GetShortStatus">GetShortStatus</a></td><td>
Gets a short one-line status of this <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_IncrementProcessedMeasurements">IncrementProcessedMeasurements</a></td><td>
Safely increments the total processed measurements.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_Initialize">Initialize</a></td><td>
Initializes OutputAdapterBase.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterBase_Initialize">AdapterBase.Initialize()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnConfigurationChanged">OnConfigurationChanged</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterBase_ConfigurationChanged">ConfigurationChanged</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_OnConnected">OnConnected</a></td><td>
Called when data output source connection is established.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_OnDisconnected">OnDisconnected</a></td><td>
Called when data input source is disconnected.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnInputMeasurementKeysUpdated">OnInputMeasurementKeysUpdated</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterBase_InputMeasurementKeysUpdated">InputMeasurementKeysUpdated</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnOutputMeasurementsUpdated">OnOutputMeasurementsUpdated</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_AdapterBase_OutputMeasurementsUpdated">OutputMeasurementsUpdated</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnProcessException_1">OnProcessException(Exception)</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_ProcessException">ProcessException</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnProcessException">OnProcessException(MessageLevel, Exception, String, MessageFlags)</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_ProcessException">ProcessException</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnStatusMessage_1">OnStatusMessage(String)</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_StatusMessage">StatusMessage</a> event.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnStatusMessage_2">OnStatusMessage(String, Object[])</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_StatusMessage">StatusMessage</a> event with a formatted status message.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_OnStatusMessage">OnStatusMessage(MessageLevel, String, String, MessageFlags)</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_AdapterBase_StatusMessage">StatusMessage</a> event and sends this data to the <a href="T_GSF_Diagnostics_Logger">Logger</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_OnUnprocessedMeasurements">OnUnprocessedMeasurements</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_OutputAdapterBase_UnprocessedMeasurements">UnprocessedMeasurements</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_ProcessMeasurements">ProcessMeasurements</a></td><td>
Serializes measurements to data output stream.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_QueueMeasurementForProcessing">QueueMeasurementForProcessing</a></td><td>
Queues a single measurement for processing. Measurement is automatically filtered to the defined <a href="P_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeys">InputMeasurementKeys</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_QueueMeasurementsForProcessing">QueueMeasurementsForProcessing</a></td><td>
Queues a collection of measurements for processing. Measurements are automatically filtered to the defined <a href="P_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeys">InputMeasurementKeys</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_RefreshMetadata">RefreshMetadata</a></td><td>
Initiates request for metadata refresh for OutputAdapterBase, if implemented.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_RemoveMeasurements">RemoveMeasurements</a></td><td>
This removes a range of measurements from the internal measurement queue.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_SetInitializedState">SetInitializedState</a></td><td>
Manually sets the initialized state of the <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_AdapterBase_SetTemporalConstraint">SetTemporalConstraint</a></td><td>
Defines a temporal processing constraint for the adapter.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_Start">Start</a></td><td>
Starts this OutputAdapterBase and initiates connection cycle to data output stream.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterBase_Start">AdapterBase.Start()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_Stop">Stop</a></td><td>
Stops this OutputAdapterBase and disconnects from data output stream.
 (Overrides <a href="M_GSF_TimeSeries_Adapters_AdapterBase_Stop">AdapterBase.Stop()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#outputadapterbase-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterBase_ConfigurationChanged">ConfigurationChanged</a></td><td>
Event is raised when adapter is aware of a configuration change.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterBase_Disposed">Disposed</a></td><td>
Event is raised when <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a> is disposed.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterBase_InputMeasurementKeysUpdated">InputMeasurementKeysUpdated</a></td><td>
Event is raised when <a href="P_GSF_TimeSeries_Adapters_AdapterBase_InputMeasurementKeys">InputMeasurementKeys</a> are updated.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterBase_OutputMeasurementsUpdated">OutputMeasurementsUpdated</a></td><td>
Event is raised when <a href="P_GSF_TimeSeries_Adapters_AdapterBase_OutputMeasurements">OutputMeasurements</a> are updated.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterBase_ProcessException">ProcessException</a></td><td>
Event is raised when there is an exception encountered while processing.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_AdapterBase_StatusMessage">StatusMessage</a></td><td>
Provides status messages to consumer.
 (Inherited from <a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_OutputAdapterBase_UnprocessedMeasurements">UnprocessedMeasurements</a></td><td>
Event is raised every five seconds allowing host to track total number of unprocessed measurements.</td></tr></table>&nbsp;
<a href="#outputadapterbase-class">Back to Top</a>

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
<a href="#outputadapterbase-class">Back to Top</a>

## Remarks
This base class acts as a measurement queue so that output adapters can temporarily go offline without losing any measurements to be processed. Derived classes are expected to override <a href="M_GSF_TimeSeries_Adapters_OutputAdapterBase_ProcessMeasurements">ProcessMeasurements(IMeasurement[])</a> to handle queued measurements.

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />
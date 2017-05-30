# ActionAdapterBase Class
 

Represents the base class for action adapters.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_TimeSeries_ConcentratorBase">GSF.TimeSeries.ConcentratorBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.TimeSeries.Adapters.ActionAdapterBase<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class ActionAdapterBase : <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>, 
	<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>, <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**VB**<br />
``` VB
Public MustInherit Class ActionAdapterBase
	Inherits <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>
	Implements <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>, <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**C++**<br />
``` C++
public ref class ActionAdapterBase abstract : public <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>, 
	<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>, <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ActionAdapterBase =  
    class
        inherit <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>
        interface <a href="T_GSF_TimeSeries_Adapters_IActionAdapter">IActionAdapter</a>
        interface <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Adapters.ActionAdapterBase = function();

Type.createClass(
	'GSF.TimeSeries.Adapters.ActionAdapterBase',
	<a href="T_GSF_TimeSeries_ConcentratorBase">GSF.TimeSeries.ConcentratorBase</a>,
	<a href="T_GSF_TimeSeries_Adapters_IActionAdapter">GSF.TimeSeries.Adapters.IActionAdapter</a>,
	<a href="T_GSF_TimeSeries_Adapters_IAdapter">GSF.TimeSeries.Adapters.IAdapter</a>,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>);
```

The ActionAdapterBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase__ctor">ActionAdapterBase</a></td><td>
Creates a new ActionAdapterBase.</td></tr></table>&nbsp;
<a href="#actionadapterbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_AllowPreemptivePublishing">AllowPreemptivePublishing</a></td><td>
Gets or sets flag that allows system to preemptively publish frames assuming all <a href="P_GSF_TimeSeries_ConcentratorBase_ExpectedMeasurements">ExpectedMeasurements</a> have arrived.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_AllowSortsByArrival">AllowSortsByArrival</a></td><td>
Gets or sets flag that determines whether or not to allow incoming measurements with bad timestamps to be sorted by arrival time.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_AutoStart">AutoStart</a></td><td>
Gets or sets flag indicating if adapter should automatically start or otherwise connect on demand.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_AveragePublicationTimePerFrame">AveragePublicationTimePerFrame</a></td><td>
Gets the average required frame publication time, in seconds.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_ConnectionInfo">ConnectionInfo</a></td><td>
Gets connection info for adapter, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_ConnectionString">ConnectionString</a></td><td>
Gets or sets key/value pair connection information specific to action adapter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_DataSource">DataSource</a></td><td>
Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> based data source available to this ActionAdapterBase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_DiscardedMeasurements">DiscardedMeasurements</a></td><td>
Gets the total number of measurements that have been discarded because of old timestamps (i.e., measurements that were outside the time deviation tolerance from base time, past or future).
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_DownsampledMeasurements">DownsampledMeasurements</a></td><td>
Gets the total number of down-sampled measurements processed by the concentrator.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_DownsamplingMethod">DownsamplingMethod</a></td><td>
Gets or sets the <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> to be used by the concentrator.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_Enabled">Enabled</a></td><td>
Gets or sets the current enabled state of concentrator.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_ExpectedMeasurements">ExpectedMeasurements</a></td><td>
Gets or sets the expected number of measurements to be assigned to a single frame.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_FramesAheadOfSchedule">FramesAheadOfSchedule</a></td><td>
Gets the total number of frames ahead of schedule processed by the concentrator.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_FramesPerSecond">FramesPerSecond</a></td><td>
Gets or sets the number of frames per second.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_ID">ID</a></td><td>
Gets or sets numeric ID associated with this action adapter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_IgnoreBadTimestamps">IgnoreBadTimestamps</a></td><td>
Gets or sets flag that determines if bad timestamps (as determined by measurement's timestamp quality) should be ignored when sorting measurements.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_InitializationTimeout">InitializationTimeout</a></td><td>
Gets or sets maximum time system will wait during <a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_Start">Start()</a> for initialization.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_Initialized">Initialized</a></td><td>
Gets or sets flag indicating if the action adapter has been initialized successfully.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_InputMeasurementKeys">InputMeasurementKeys</a></td><td>
Gets or sets primary keys of input measurements the action adapter expects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_InputSourceIDs">InputSourceIDs</a></td><td>
Gets or sets <a href="P_GSF_TimeSeries_MeasurementKey_Source">Source</a> values used to filter input measurement keys.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_LagTicks">LagTicks</a></td><td>
Gets defined past time deviation tolerance, in ticks.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_LagTime">LagTime</a></td><td>
Gets or sets the allowed past time deviation tolerance, in seconds (can be sub-second).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_LastDiscardedMeasurement">LastDiscardedMeasurement</a></td><td>
Gets a reference the last <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that was discarded by the concentrator.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_LastDiscardedMeasurementLatency">LastDiscardedMeasurementLatency</a></td><td>
Gets the calculated latency of the last <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that was discarded by the concentrator.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_LastFrame">LastFrame</a></td><td>
Gets reference to the last published <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_LatestMeasurements">LatestMeasurements</a></td><td>
Gets reference to the collection of absolute latest received measurement values.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_LeadTime">LeadTime</a></td><td>
Gets or sets the allowed future time deviation tolerance, in seconds (can be sub-second).</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_Log">Log</a></td><td>
Log messages generated by an adapter.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_MaximumPublicationTimeout">MaximumPublicationTimeout</a></td><td>
Gets or sets the maximum frame publication timeout in milliseconds, set to <a href="http://msdn2.microsoft.com/en-us/library/65fh19xy" target="_blank">Infinite</a>(-1) to wait indefinitely.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_MeasurementsSortedByArrival">MeasurementsSortedByArrival</a></td><td>
Gets the total number of measurements that were sorted by arrival because the measurement reported a bad timestamp quality.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_MinimumMeasurementsToUse">MinimumMeasurementsToUse</a></td><td>
Gets or sets minimum number of input measurements required for adapter. Set to -1 to require all.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_MissedSortsByTimeout">MissedSortsByTimeout</a></td><td>
Gets the total number of missed sorts by timeout processed by the concentrator.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_Name">Name</a></td><td>
Gets name of the action adapter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_OutputMeasurements">OutputMeasurements</a></td><td>
Gets or sets output measurements that the action adapter will produce, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_OutputSourceIDs">OutputSourceIDs</a></td><td>
Gets or sets <a href="P_GSF_TimeSeries_MeasurementKey_Source">Source</a> values used to filter output measurements.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_PerformTimestampReasonabilityCheck">PerformTimestampReasonabilityCheck</a></td><td>
Gets or sets flag that determines if timestamp reasonability checks should be performed on incoming measurements (i.e., measurement timestamps are compared to system clock for reasonability using <a href="P_GSF_TimeSeries_ConcentratorBase_LeadTime">LeadTime</a> tolerance).
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_ProcessByReceivedTimestamp">ProcessByReceivedTimestamp</a></td><td>
Gets or sets flag that determines if concentrator should sort measurements by received time.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_ProcessedMeasurements">ProcessedMeasurements</a></td><td>
Gets the total number of measurements successfully sorted.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_ProcessingInterval">ProcessingInterval</a></td><td>
Gets or sets the desired processing interval, in milliseconds, for the adapter.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_PublishedFrames">PublishedFrames</a></td><td>
Gets the total number of published frames.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_PublishedMeasurements">PublishedMeasurements</a></td><td>
Gets the total number of published measurements.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_QueueState">QueueState</a></td><td>
Gets detailed state of concentrator frame queue.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_RealTime">RealTime</a></td><td>
Gets the most accurate time value that is available. If <a href="P_GSF_TimeSeries_ConcentratorBase_UseLocalClockAsRealTime">UseLocalClockAsRealTime</a> = `true`, then this function will return <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>. Otherwise, this function will return the timestamp of the most recent measurement, or <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a> if no measurement timestamps are within time deviation tolerances as specified by the <a href="P_GSF_TimeSeries_ConcentratorBase_LeadTime">LeadTime</a> value.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_ReceivedMeasurements">ReceivedMeasurements</a></td><td>
Gets the total number of measurements ever requested for sorting.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_RequestedInputMeasurementKeys">RequestedInputMeasurementKeys</a></td><td>
Gets or sets input measurement keys that are requested by other adapters based on what adapter says it can provide.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_RequestedOutputMeasurementKeys">RequestedOutputMeasurementKeys</a></td><td>
Gets or sets output measurement keys that are requested by other adapters based on what adapter says it can provide.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_RespectInputDemands">RespectInputDemands</a></td><td>
Gets or sets flag indicating if action adapter should respect auto-start requests based on input demands.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_RespectOutputDemands">RespectOutputDemands</a></td><td>
Gets or sets flag indicating if action adapter should respect auto-start requests based on output demands.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_RoundToNearestTimestamp">RoundToNearestTimestamp</a></td><td>
Gets or sets a value to indicate whether the concentrator should round to the nearest frame timestamp rather than rounding down to the nearest timestamps.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_RunTime">RunTime</a></td><td>
Gets the total amount of time, in seconds, that the concentrator has been active.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_Settings">Settings</a></td><td>
Gets settings <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> parsed when <a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_ConnectionString">ConnectionString</a> was assigned.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_StartTime">StartTime</a></td><td>
Gets the UTC time the concentrator was started.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_StartTimeConstraint">StartTimeConstraint</a></td><td>
Gets the start time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_Status">Status</a></td><td>
Returns the detailed status of the action adapter.
 (Overrides <a href="P_GSF_TimeSeries_ConcentratorBase_Status">ConcentratorBase.Status</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_StopTime">StopTime</a></td><td>
Gets the UTC time the concentrator was stopped.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_StopTimeConstraint">StopTimeConstraint</a></td><td>
Gets the stop time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_SupportsTemporalProcessing">SupportsTemporalProcessing</a></td><td>
Gets the flag indicating if this adapter supports temporal processing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_TicksPerFrame">TicksPerFrame</a></td><td>
Gets the number of ticks per frame.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_TimeResolution">TimeResolution</a></td><td>
Gets or sets the maximum time resolution, in ticks, to use when sorting measurements by timestamps into their proper destination frame.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_TotalPublicationTime">TotalPublicationTime</a></td><td>
Gets the total number of seconds frames have spent in the publication process since concentrator started.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_TrackLatestMeasurements">TrackLatestMeasurements</a></td><td>
Gets or sets flag to start tracking the absolute latest received measurement values.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_UseLocalClockAsRealTime">UseLocalClockAsRealTime</a></td><td>
Gets or sets flag that determines whether or not to use the local clock time as real-time.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_UsePrecisionTimer">UsePrecisionTimer</a></td><td>
Gets or sets flag that determines if precision timer should be used for frame publication.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_WaitHandleExpirations">WaitHandleExpirations</a></td><td>
Gets the total number of wait handle expirations encountered due to delayed precision timer releases.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr></table>&nbsp;
<a href="#actionadapterbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_AssignMeasurementToFrame">AssignMeasurementToFrame</a></td><td>
Assigns <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> to its associated <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_CreateNewFrame">CreateNewFrame</a></td><td>
Creates a new <a href="T_GSF_TimeSeries_IFrame">IFrame</a> for the given *timestamp*.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a> object.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ActionAdapterBase object and optionally releases the managed resources.
 (Overrides <a href="M_GSF_TimeSeries_ConcentratorBase_Dispose_1">ConcentratorBase.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_ExamineQueueState">ExamineQueueState</a></td><td>
Examines the concentrator frame queue state of the ActionAdapterBase.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a> object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for the current ActionAdapterBase.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_GetShortStatus">GetShortStatus</a></td><td>
Gets a short one-line status of this ActionAdapterBase.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_Initialize">Initialize</a></td><td>
Initializes ActionAdapterBase.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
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
Resets the statistics of the ActionAdapterBase.
 (Overrides <a href="M_GSF_TimeSeries_ConcentratorBase_ResetStatistics">ConcentratorBase.ResetStatistics()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_SecondsFromRealTime">SecondsFromRealTime</a></td><td>
Returns the deviation, in seconds, that the given number of ticks is from real-time (i.e., <a href="P_GSF_TimeSeries_ConcentratorBase_RealTime">RealTime</a>).
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_SetInitializedState">SetInitializedState</a></td><td>
Manually sets the initialized state of the ActionAdapterBase.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_SetTemporalConstraint">SetTemporalConstraint</a></td><td>
Defines a temporal processing constraint for the adapter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_SortMeasurement">SortMeasurement</a></td><td>
Sorts the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> placing the data point in its proper <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_SortMeasurements">SortMeasurements</a></td><td>
Sorts each <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> placing each data point in its proper <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_Start">Start</a></td><td>
Starts the ActionAdapterBase or restarts it if it is already running.
 (Overrides <a href="M_GSF_TimeSeries_ConcentratorBase_Start">ConcentratorBase.Start()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_Stop">Stop</a></td><td>
Stops the ActionAdapterBase.
 (Overrides <a href="M_GSF_TimeSeries_ConcentratorBase_Stop">ConcentratorBase.Stop()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_TryGetMinimumNeededMeasurements">TryGetMinimumNeededMeasurements</a></td><td>
Attempts to retrieve the minimum needed number of measurements from the frame (as specified by MinimumMeasurementsToUse)</td></tr></table>&nbsp;
<a href="#actionadapterbase-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_ActionAdapterBase_ConfigurationChanged">ConfigurationChanged</a></td><td>
Event is raised when adapter is aware of a configuration change.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_ConcentratorBase_DiscardingMeasurements">DiscardingMeasurements</a></td><td>
This event is raised if there are any measurements being discarded during the sorting process.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_ConcentratorBase_Disposed">Disposed</a></td><td>
This event is raised when <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a> is disposed.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_ActionAdapterBase_InputMeasurementKeysUpdated">InputMeasurementKeysUpdated</a></td><td>
Event is raised when <a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_InputMeasurementKeys">InputMeasurementKeys</a> are updated.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_ActionAdapterBase_NewMeasurements">NewMeasurements</a></td><td>
Provides new measurements from action adapter.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_ActionAdapterBase_OutputMeasurementsUpdated">OutputMeasurementsUpdated</a></td><td>
Event is raised when <a href="P_GSF_TimeSeries_Adapters_ActionAdapterBase_OutputMeasurements">OutputMeasurements</a> are updated.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_ConcentratorBase_ProcessException">ProcessException</a></td><td>
This event is raised if there is an exception encountered while attempting to process a frame in the sample queue.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_ActionAdapterBase_StatusMessage">StatusMessage</a></td><td>
Provides status messages to consumer.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_ConcentratorBase_UnpublishedSamples">UnpublishedSamples</a></td><td>
This event is raised every 5 seconds allowing consumer to track current number of unpublished seconds of data in the queue.
 (Inherited from <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a>.)</td></tr></table>&nbsp;
<a href="#actionadapterbase-class">Back to Top</a>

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
<a href="#actionadapterbase-class">Back to Top</a>

## Remarks
This base class acts as a measurement concentrator which time aligns all incoming measurements for proper processing. Derived classes are expected to override <a href="M_GSF_TimeSeries_ConcentratorBase_PublishFrame">PublishFrame(IFrame, Int32)</a> to handle time aligned measurements and call <a href="M_GSF_TimeSeries_Adapters_ActionAdapterBase_OnNewMeasurements">OnNewMeasurements(ICollection(IMeasurement))</a> for any new measurements that may get created.

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />
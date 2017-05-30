# ConcentratorBase Class
 

Measurement concentrator base class.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.ConcentratorBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">GSF.TimeSeries.Adapters.ActionAdapterBase</a><br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class ConcentratorBase : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public MustInherit Class ConcentratorBase
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class ConcentratorBase abstract : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ConcentratorBase =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.ConcentratorBase = function();

Type.createClass(
	'GSF.TimeSeries.ConcentratorBase',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The ConcentratorBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase__ctor">ConcentratorBase()</a></td><td>
Creates a new ConcentratorBase.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase__ctor_1">ConcentratorBase(Int32, Double, Double)</a></td><td>
Creates a new ConcentratorBase from specified parameters.</td></tr></table>&nbsp;
<a href="#concentratorbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_AllowPreemptivePublishing">AllowPreemptivePublishing</a></td><td>
Gets or sets flag that allows system to preemptively publish frames assuming all <a href="P_GSF_TimeSeries_ConcentratorBase_ExpectedMeasurements">ExpectedMeasurements</a> have arrived.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_AllowSortsByArrival">AllowSortsByArrival</a></td><td>
Gets or sets flag that determines whether or not to allow incoming measurements with bad timestamps to be sorted by arrival time.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_AveragePublicationTimePerFrame">AveragePublicationTimePerFrame</a></td><td>
Gets the average required frame publication time, in seconds.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_DiscardedMeasurements">DiscardedMeasurements</a></td><td>
Gets the total number of measurements that have been discarded because of old timestamps (i.e., measurements that were outside the time deviation tolerance from base time, past or future).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_DownsampledMeasurements">DownsampledMeasurements</a></td><td>
Gets the total number of down-sampled measurements processed by the concentrator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_DownsamplingMethod">DownsamplingMethod</a></td><td>
Gets or sets the <a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a> to be used by the concentrator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_Enabled">Enabled</a></td><td>
Gets or sets the current enabled state of concentrator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_ExpectedMeasurements">ExpectedMeasurements</a></td><td>
Gets or sets the expected number of measurements to be assigned to a single frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_FramesAheadOfSchedule">FramesAheadOfSchedule</a></td><td>
Gets the total number of frames ahead of schedule processed by the concentrator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_FramesPerSecond">FramesPerSecond</a></td><td>
Gets or sets the number of frames per second.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_IgnoreBadTimestamps">IgnoreBadTimestamps</a></td><td>
Gets or sets flag that determines if bad timestamps (as determined by measurement's timestamp quality) should be ignored when sorting measurements.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_LagTicks">LagTicks</a></td><td>
Gets defined past time deviation tolerance, in ticks.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_LagTime">LagTime</a></td><td>
Gets or sets the allowed past time deviation tolerance, in seconds (can be sub-second).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_LastDiscardedMeasurement">LastDiscardedMeasurement</a></td><td>
Gets a reference the last <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that was discarded by the concentrator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_LastDiscardedMeasurementLatency">LastDiscardedMeasurementLatency</a></td><td>
Gets the calculated latency of the last <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that was discarded by the concentrator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_LastFrame">LastFrame</a></td><td>
Gets reference to the last published <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_LatestMeasurements">LatestMeasurements</a></td><td>
Gets reference to the collection of absolute latest received measurement values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_LeadTime">LeadTime</a></td><td>
Gets or sets the allowed future time deviation tolerance, in seconds (can be sub-second).</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_Log">Log</a></td><td>
Log messages generated by an adapter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_MaximumPublicationTimeout">MaximumPublicationTimeout</a></td><td>
Gets or sets the maximum frame publication timeout in milliseconds, set to <a href="http://msdn2.microsoft.com/en-us/library/65fh19xy" target="_blank">Infinite</a>(-1) to wait indefinitely.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_MeasurementsSortedByArrival">MeasurementsSortedByArrival</a></td><td>
Gets the total number of measurements that were sorted by arrival because the measurement reported a bad timestamp quality.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_MissedSortsByTimeout">MissedSortsByTimeout</a></td><td>
Gets the total number of missed sorts by timeout processed by the concentrator.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_PerformTimestampReasonabilityCheck">PerformTimestampReasonabilityCheck</a></td><td>
Gets or sets flag that determines if timestamp reasonability checks should be performed on incoming measurements (i.e., measurement timestamps are compared to system clock for reasonability using <a href="P_GSF_TimeSeries_ConcentratorBase_LeadTime">LeadTime</a> tolerance).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_ProcessByReceivedTimestamp">ProcessByReceivedTimestamp</a></td><td>
Gets or sets flag that determines if concentrator should sort measurements by received time.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_ProcessedMeasurements">ProcessedMeasurements</a></td><td>
Gets the total number of measurements successfully sorted.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_ProcessingInterval">ProcessingInterval</a></td><td>
Gets or sets the desired processing interval, in milliseconds, for the adapter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_PublishedFrames">PublishedFrames</a></td><td>
Gets the total number of published frames.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_PublishedMeasurements">PublishedMeasurements</a></td><td>
Gets the total number of published measurements.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_QueueState">QueueState</a></td><td>
Gets detailed state of concentrator frame queue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_RealTime">RealTime</a></td><td>
Gets the most accurate time value that is available. If <a href="P_GSF_TimeSeries_ConcentratorBase_UseLocalClockAsRealTime">UseLocalClockAsRealTime</a> = `true`, then this function will return <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a>. Otherwise, this function will return the timestamp of the most recent measurement, or <a href="http://msdn2.microsoft.com/en-us/library/89w2e3y3" target="_blank">UtcNow</a> if no measurement timestamps are within time deviation tolerances as specified by the <a href="P_GSF_TimeSeries_ConcentratorBase_LeadTime">LeadTime</a> value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_ReceivedMeasurements">ReceivedMeasurements</a></td><td>
Gets the total number of measurements ever requested for sorting.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_RoundToNearestTimestamp">RoundToNearestTimestamp</a></td><td>
Gets or sets a value to indicate whether the concentrator should round to the nearest frame timestamp rather than rounding down to the nearest timestamps.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_RunTime">RunTime</a></td><td>
Gets the total amount of time, in seconds, that the concentrator has been active.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_StartTime">StartTime</a></td><td>
Gets the UTC time the concentrator was started.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_Status">Status</a></td><td>
Gets current detailed state and status of concentrator for display purposes.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_StopTime">StopTime</a></td><td>
Gets the UTC time the concentrator was stopped.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_TicksPerFrame">TicksPerFrame</a></td><td>
Gets the number of ticks per frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_TimeResolution">TimeResolution</a></td><td>
Gets or sets the maximum time resolution, in ticks, to use when sorting measurements by timestamps into their proper destination frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_TotalPublicationTime">TotalPublicationTime</a></td><td>
Gets the total number of seconds frames have spent in the publication process since concentrator started.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_TrackLatestMeasurements">TrackLatestMeasurements</a></td><td>
Gets or sets flag to start tracking the absolute latest received measurement values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_UseLocalClockAsRealTime">UseLocalClockAsRealTime</a></td><td>
Gets or sets flag that determines whether or not to use the local clock time as real-time.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_UsePrecisionTimer">UsePrecisionTimer</a></td><td>
Gets or sets flag that determines if precision timer should be used for frame publication.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ConcentratorBase_WaitHandleExpirations">WaitHandleExpirations</a></td><td>
Gets the total number of wait handle expirations encountered due to delayed precision timer releases.</td></tr></table>&nbsp;
<a href="#concentratorbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_AssignMeasurementToFrame">AssignMeasurementToFrame</a></td><td>
Assigns <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> to its associated <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_CreateNewFrame">CreateNewFrame</a></td><td>
Creates a new <a href="T_GSF_TimeSeries_IFrame">IFrame</a> for the given *timestamp*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the ConcentratorBase object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ConcentratorBase object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the ConcentratorBase object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_MillisecondsFromRealTime">MillisecondsFromRealTime</a></td><td>
Returns the deviation, in milliseconds, that the given number of ticks is from real-time (i.e., <a href="P_GSF_TimeSeries_ConcentratorBase_RealTime">RealTime</a>).</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_OnDiscardingMeasurements">OnDiscardingMeasurements</a></td><td>
Raises the <a href="E_GSF_TimeSeries_ConcentratorBase_DiscardingMeasurements">DiscardingMeasurements</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_OnProcessException_1">OnProcessException(Exception)</a></td><td> **Obsolete. **
Raises the <a href="E_GSF_TimeSeries_ConcentratorBase_ProcessException">ProcessException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_OnProcessException">OnProcessException(MessageLevel, Exception, String, MessageFlags)</a></td><td>
Raises the <a href="E_GSF_TimeSeries_ConcentratorBase_ProcessException">ProcessException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_OnUnpublishedSamples">OnUnpublishedSamples</a></td><td>
Raises the <a href="E_GSF_TimeSeries_ConcentratorBase_UnpublishedSamples">UnpublishedSamples</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_PublishFrame">PublishFrame</a></td><td>
Publish <a href="T_GSF_TimeSeries_IFrame">IFrame</a> of time-aligned collection of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values that arrived within the concentrator's defined <a href="P_GSF_TimeSeries_ConcentratorBase_LagTime">LagTime</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_ResetStatistics">ResetStatistics</a></td><td>
Resets the statistics of the concentrator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_SecondsFromRealTime">SecondsFromRealTime</a></td><td>
Returns the deviation, in seconds, that the given number of ticks is from real-time (i.e., <a href="P_GSF_TimeSeries_ConcentratorBase_RealTime">RealTime</a>).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_SortMeasurement">SortMeasurement</a></td><td>
Sorts the <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> placing the data point in its proper <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_SortMeasurements">SortMeasurements</a></td><td>
Sorts each <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> placing each data point in its proper <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_Start">Start</a></td><td>
Starts the concentrator, if it is not already running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ConcentratorBase_Stop">Stop</a></td><td>
Stops the concentrator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#concentratorbase-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_ConcentratorBase_DiscardingMeasurements">DiscardingMeasurements</a></td><td>
This event is raised if there are any measurements being discarded during the sorting process.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_ConcentratorBase_Disposed">Disposed</a></td><td>
This event is raised when ConcentratorBase is disposed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_ConcentratorBase_ProcessException">ProcessException</a></td><td>
This event is raised if there is an exception encountered while attempting to process a frame in the sample queue.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_ConcentratorBase_UnpublishedSamples">UnpublishedSamples</a></td><td>
This event is raised every 5 seconds allowing consumer to track current number of unpublished seconds of data in the queue.</td></tr></table>&nbsp;
<a href="#concentratorbase-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#concentratorbase-class">Back to Top</a>

## Remarks

This class synchronizes (i.e., sorts by timestamp) real-time measurements.

Note that your lag time should be defined as it relates to the rate at which data is coming into the concentrator. Make sure you allow enough time for transmission of data over the network allowing any needed time for possible network congestion. Lead time should be defined as your confidence in the accuracy of your local clock (e.g., if you set lead time to 2, this means you trust that your local clock is within plus or minus 2 seconds of real-time.)

This concentrator is designed to sort measurements being transmitted in real-time for data being sent at rates of at least 1 sample per second. Slower rates (e.g., once every few seconds) are not supported since sorting data at these speeds would be trivial. There is no defined maximum number of supported samples per second - but keep in mind that CPU utilization will increase as the measurement volume and frame rate increase.


## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />
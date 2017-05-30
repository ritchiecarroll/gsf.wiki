# DataGapRecoverer Class
 

Represents a data gap recovery module.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.Transport.DataGapRecoverer<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class DataGapRecoverer : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**VB**<br />
``` VB
Public Class DataGapRecoverer
	Implements <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**C++**<br />
``` C++
public ref class DataGapRecoverer : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**F#**<br />
``` F#
type DataGapRecoverer =  
    class
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.DataGapRecoverer = function();

Type.createClass(
	'GSF.TimeSeries.Transport.DataGapRecoverer',
	null,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>);
```

The DataGapRecoverer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataGapRecoverer__ctor">DataGapRecoverer</a></td><td>
Creates a new DataGapRecoverer.</td></tr></table>&nbsp;
<a href="#datagaprecoverer-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_ConnectionString">ConnectionString</a></td><td>
Gets or sets connection string that will be used to make a temporal subscription when recovering data for an <a href="T_GSF_IO_Outage">Outage</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_ConstraintParameters">ConstraintParameters</a></td><td>
Gets or sets any additional constraint parameters that will be supplied to adapters in temporal subscription used when recovering data for an <a href="T_GSF_IO_Outage">Outage</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_DataGapLog">DataGapLog</a></td><td>
Gets reference to the data gap <a href="T_GSF_IO_OutageLog">OutageLog</a> for this DataGapRecoverer.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_DataGapLogProcessor">DataGapLogProcessor</a></td><td>
Gets reference to the data gap <a href="T_GSF_IO_OutageLogProcessor">OutageLogProcessor</a> for this DataGapRecoverer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_DataMonitoringInterval">DataMonitoringInterval</a></td><td>
Gets or sets the interval, in seconds, over which the data monitor will check for new data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_DataSource">DataSource</a></td><td>
Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> based data source available to this DataGapRecoverer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the DataGapRecoverer is enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_EndRecoveryBuffer">EndRecoveryBuffer</a></td><td>
Gets or sets end buffer time, in seconds, to add to end of outage window to ensure all missing data is recovered.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_FilterExpression">FilterExpression</a></td><td>
Gets or sets the filter expression used to define which measurements are being requested for data recovery during an <a href="T_GSF_IO_Outage">Outage</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_Log">Log</a></td><td>
Log messages generated by an adapter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_LoggingPath">LoggingPath</a></td><td>
Gets or sets logging path to be used to be runtime and outage logs of the subscriber which are required for automated data recovery.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_MaximumRecoverySpan">MaximumRecoverySpan</a></td><td>
Gets to sets the maximum time span, in seconds, for which a data recovery will be attempted. Set to <a href="http://msdn2.microsoft.com/en-us/library/t4y9zzec" target="_blank">MaxValue</a> for no maximum.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_MinimumRecoverySpan">MinimumRecoverySpan</a></td><td>
Gets to sets the minimum time span, in seconds, for which a data recovery will be attempted. Set to zero for no minimum.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_RecoveryProcessingInterval">RecoveryProcessingInterval</a></td><td>
Gets or sets the data recovery processing interval, in whole milliseconds, to use in the temporal data subscription when recovering data for an <a href="T_GSF_IO_Outage">Outage</a>.<br /> A value of `-1` indicates the default processing interval will be requested.<br /> A value of `0` indicates data will be processed as fast as possible.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_RecoveryStartDelay">RecoveryStartDelay</a></td><td>
Gets or sets the minimum time delay, in seconds, to wait before starting the data recovery for an <a href="T_GSF_IO_Outage">Outage</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_SourceConnectionName">SourceConnectionName</a></td><td>
Gets or sets name of source connection device (e.g., a data subscriber).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_StartRecoveryBuffer">StartRecoveryBuffer</a></td><td>
Gets or sets start buffer time, in seconds, to add to start of outage window to ensure all missing data is recovered.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_Status">Status</a></td><td>
Gets the status of this DataGapRecoverer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_TemporalSubscriptionStatus">TemporalSubscriptionStatus</a></td><td>
Gets the status of the temporal <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a> used to query historical data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_UseMillisecondResolution">UseMillisecondResolution</a></td><td>
Gets or sets the flag that determines whether measurement timestamps use millisecond resolution. If false, time will be of <a href="T_GSF_Ticks">Ticks</a> resolution.</td></tr></table>&nbsp;
<a href="#datagaprecoverer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataGapRecoverer_Dispose">Dispose()</a></td><td>
Releases all the resources used by the DataGapRecoverer object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataGapRecoverer_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the DataGapRecoverer object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataGapRecoverer_DumpOutageLog">DumpOutageLog</a></td><td>
Produces a dump of the contents of the outage log.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataGapRecoverer_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the DataGapRecoverer object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataGapRecoverer_Initialize">Initialize</a></td><td>
Initializes the DataGapRecoverer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataGapRecoverer_LogDataGap">LogDataGap</a></td><td>
Logs a new data gap for processing.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataGapRecoverer_OnProcessException">OnProcessException</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataGapRecoverer_ProcessException">ProcessException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataGapRecoverer_OnRecoveredMeasurements">OnRecoveredMeasurements</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataGapRecoverer_RecoveredMeasurements">RecoveredMeasurements</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_DataGapRecoverer_OnStatusMessage">OnStatusMessage</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Transport_DataGapRecoverer_StatusMessage">StatusMessage</a> event and sends this data to the <a href="T_GSF_Diagnostics_Logger">Logger</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataGapRecoverer_RemoveDataGap">RemoveDataGap</a></td><td>
Removes a data gap from the outage log so that it will not be processed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#datagaprecoverer-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataGapRecoverer_Disposed">Disposed</a></td><td>
Raised after the DataGapRecoverer has been properly disposed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataGapRecoverer_ProcessException">ProcessException</a></td><td>
Event is raised when there is an exception encountered during DataGapRecoverer processing.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataGapRecoverer_RecoveredMeasurements">RecoveredMeasurements</a></td><td>
Provides recovered measurements from temporal subscription.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Transport_DataGapRecoverer_StatusMessage">StatusMessage</a></td><td>
Provides status messages to consumer.</td></tr></table>&nbsp;
<a href="#datagaprecoverer-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataGapRecoverer_DefaultDataMonitoringInterval">DefaultDataMonitoringInterval</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_DataMonitoringInterval">DataMonitoringInterval</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataGapRecoverer_DefaultEndRecoveryBuffer">DefaultEndRecoveryBuffer</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_EndRecoveryBuffer">EndRecoveryBuffer</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataGapRecoverer_DefaultFilterExpression">DefaultFilterExpression</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_FilterExpression">FilterExpression</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataGapRecoverer_DefaultMaximumRecoverySpan">DefaultMaximumRecoverySpan</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_MaximumRecoverySpan">MaximumRecoverySpan</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataGapRecoverer_DefaultMinimumRecoverySpan">DefaultMinimumRecoverySpan</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_MinimumRecoverySpan">MinimumRecoverySpan</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataGapRecoverer_DefaultRecoveryProcessingInterval">DefaultRecoveryProcessingInterval</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_RecoveryProcessingInterval">RecoveryProcessingInterval</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataGapRecoverer_DefaultRecoveryStartDelay">DefaultRecoveryStartDelay</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_RecoveryStartDelay">RecoveryStartDelay</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataGapRecoverer_DefaultStartRecoveryBuffer">DefaultStartRecoveryBuffer</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_StartRecoveryBuffer">StartRecoveryBuffer</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_TimeSeries_Transport_DataGapRecoverer_DefaultUseMillisecondResolution">DefaultUseMillisecondResolution</a></td><td>
Default value for <a href="P_GSF_TimeSeries_Transport_DataGapRecoverer_UseMillisecondResolution">UseMillisecondResolution</a>.</td></tr></table>&nbsp;
<a href="#datagaprecoverer-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#datagaprecoverer-class">Back to Top</a>

## Remarks

Data gaps will be recovered using an unsynchronized temporal subscription.

This class expects that source historian that feeds temporal subscription will recover data in time-sorted order.


## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
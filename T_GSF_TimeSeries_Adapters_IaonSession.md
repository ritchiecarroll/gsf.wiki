# IaonSession Class
 

Represents a new Input, Action, Output interface session.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.Adapters.IaonSession<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class IaonSession : <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Class IaonSession
	Implements <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class IaonSession : <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type IaonSession =  
    class
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Adapters.IaonSession = function();

Type.createClass(
	'GSF.TimeSeries.Adapters.IaonSession',
	null,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The IaonSession type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession__ctor">IaonSession</a></td><td>
Creates a new IaonSession.</td></tr></table>&nbsp;
<a href="#iaonsession-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IaonSession_ActionAdapters">ActionAdapters</a></td><td>
Gets the action adapter collection for this IaonSession.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IaonSession_AllAdapters">AllAdapters</a></td><td>
Gets the all adapters collection for this IaonSession.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IaonSession_DataSource">DataSource</a></td><td>
Gets or sets the configuration <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> for this IaonSession.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IaonSession_InputAdapters">InputAdapters</a></td><td>
Gets the input adapter collection for this IaonSession.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IaonSession_InputMeasurementKeysRestriction">InputMeasurementKeysRestriction</a></td><td>
Gets or sets a routing table restriction for a collection of input measurement keys.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IaonSession_Name">Name</a></td><td>
Gets name assigned to this IaonSession, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IaonSession_NodeID">NodeID</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> node ID for this IaonSession.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IaonSession_OutputAdapters">OutputAdapters</a></td><td>
Gets the output adapter collection for this IaonSession.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IaonSession_RoutingTables">RoutingTables</a></td><td>
Gets the routing tables for this IaonSession.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IaonSession_Status">Status</a></td><td>
Gets the combined status of the adapters in this IaonSession.</td></tr></table>&nbsp;
<a href="#iaonsession-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_ConfigurationChangedHandler">ConfigurationChangedHandler</a></td><td>
Event handler for adapter notifications about configuration changes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_Dispose">Dispose()</a></td><td>
Releases all the resources used by the IaonSession object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the IaonSession object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_DisposedHandler">DisposedHandler</a></td><td>
Event handler for disposed events from all adapters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_ExtractTemporalConfiguration">ExtractTemporalConfiguration</a></td><td>
Extracts a configuration that supports temporal processing from an existing real-time configuration.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the IaonSession object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_GetDerivedName">GetDerivedName</a></td><td>
Gets derived name of specified object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_Initialize">Initialize</a></td><td>
Initialize and start adapters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_InputMeasurementKeysUpdatedHandler">InputMeasurementKeysUpdatedHandler</a></td><td>
Event handler for updates to adapter input measurement key definitions.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_OnConfigurationChanged">OnConfigurationChanged</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_IaonSession_ConfigurationChanged">ConfigurationChanged</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_OnDisposed">OnDisposed</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_IaonSession_Disposed">Disposed</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_OnInputMeasurementKeysUpdated">OnInputMeasurementKeysUpdated</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_IaonSession_InputMeasurementKeysUpdated">InputMeasurementKeysUpdated</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_OnOutputMeasurementsUpdated">OnOutputMeasurementsUpdated</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_IaonSession_OutputMeasurementsUpdated">OutputMeasurementsUpdated</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_OnProcessException">OnProcessException</a></td><td>
Raises <a href="E_GSF_TimeSeries_Adapters_IaonSession_ProcessException">ProcessException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_OnProcessingComplete">OnProcessingComplete</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_IaonSession_ProcessingComplete">ProcessingComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_OnStatusMessage">OnStatusMessage(Object, String, UpdateType)</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_IaonSession_StatusMessage">StatusMessage</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_OnStatusMessage_1">OnStatusMessage(Object, String, UpdateType, Object[])</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_IaonSession_StatusMessage">StatusMessage</a> event with a formatted status message.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_OnUnprocessedMeasurements">OnUnprocessedMeasurements</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_IaonSession_UnprocessedMeasurements">UnprocessedMeasurements</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_OnUnpublishedSamples">OnUnpublishedSamples</a></td><td>
Raises the <a href="E_GSF_TimeSeries_Adapters_IaonSession_UnpublishedSamples">UnpublishedSamples</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_OutputMeasurementsUpdatedHandler">OutputMeasurementsUpdatedHandler</a></td><td>
Event handler for updates to adapter output measurement definitions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_ProcessExceptionHandler">ProcessExceptionHandler</a></td><td>
Event handler for processing reported exceptions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_ProcessingCompleteHandler">ProcessingCompleteHandler</a></td><td>
Event handler for processing complete notifications from input adapters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_RecalculateRoutingTables">RecalculateRoutingTables</a></td><td>
Recalculates routing tables as long as all adapters have been initialized.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_RequestTemporalSupportHandler">RequestTemporalSupportHandler</a></td><td>
Event handler for requesting temporal support.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_StatusMessageHandler">StatusMessageHandler</a></td><td>
Event handler for reporting status messages.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_TemporalProcessingSupportExists">TemporalProcessingSupportExists</a></td><td>
Gets flag that determines if temporal processing is supported in this IaonSession.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_UnprocessedMeasurementsHandler">UnprocessedMeasurementsHandler</a></td><td>
Event handler for monitoring unprocessed measurements.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Adapters_IaonSession_UnpublishedSamplesHandler">UnpublishedSamplesHandler</a></td><td>
Event handler for monitoring unpublished samples.</td></tr></table>&nbsp;
<a href="#iaonsession-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IaonSession_ConfigurationChanged">ConfigurationChanged</a></td><td>
Event is raised when adapter is aware of a configuration change.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IaonSession_Disposed">Disposed</a></td><td>
Event is raised when this <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T)</a> is disposed or an <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> in the collection is disposed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IaonSession_InputMeasurementKeysUpdated">InputMeasurementKeysUpdated</a></td><td>
Event is raised when <a href="P_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeys">InputMeasurementKeys</a> are updated.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IaonSession_OutputMeasurementsUpdated">OutputMeasurementsUpdated</a></td><td>
Event is raised when <a href="P_GSF_TimeSeries_Adapters_IAdapter_OutputMeasurements">OutputMeasurements</a> are updated.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IaonSession_ProcessException">ProcessException</a></td><td>
Event is raised when there is an exception encountered while processing.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IaonSession_ProcessingComplete">ProcessingComplete</a></td><td>
Indicates to the host that processing for one of the input adapters has completed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IaonSession_StatusMessage">StatusMessage</a></td><td>
Provides status messages to consumer.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IaonSession_UnprocessedMeasurements">UnprocessedMeasurements</a></td><td>
Event is raised every five seconds allowing host to track total number of unprocessed measurements.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Adapters_IaonSession_UnpublishedSamples">UnpublishedSamples</a></td><td>
Event is raised every five seconds allowing consumer to track current number of unpublished seconds of data in the queue.</td></tr></table>&nbsp;
<a href="#iaonsession-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#iaonsession-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />
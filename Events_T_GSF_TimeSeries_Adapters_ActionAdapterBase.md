# ActionAdapterBase Events
 

The <a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase</a> type exposes the following members.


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
<a href="#actionadapterbase-events">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_ActionAdapterBase">ActionAdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />
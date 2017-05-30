# DataSubscriber Events
 

The <a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber</a> type exposes the following members.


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
<a href="#datasubscriber-events">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
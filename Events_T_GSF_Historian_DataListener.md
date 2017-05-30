# DataListener Events
 

The <a href="T_GSF_Historian_DataListener">DataListener</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_DataChanged">DataChanged</a></td><td>
Occurs when the <a href="P_GSF_Historian_DataListener_Data">Data</a> has changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_DataExtracted">DataExtracted</a></td><td>
Occurs when time-series data is extracted from the received packets.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_DataInitComplete">DataInitComplete</a></td><td>
Occurs when the <a href="P_GSF_Historian_DataListener_Data">Data</a> is populated completely on <a href="M_GSF_Historian_DataListener_Start">Start()</a>up.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_DataInitFailure">DataInitFailure</a></td><td>
Occurs when the <a href="P_GSF_Historian_DataListener_Data">Data</a> cannot be populated on <a href="M_GSF_Historian_DataListener_Start">Start()</a>up due to the unavailability of the <a href="P_GSF_Historian_DataListener_Server">Server</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_DataInitPartial">DataInitPartial</a></td><td>
Occurs when the <a href="P_GSF_Historian_DataListener_Data">Data</a> cannot be populated completely on <a href="M_GSF_Historian_DataListener_Start">Start()</a>up.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_DataInitStart">DataInitStart</a></td><td>
Occurs when the <a href="P_GSF_Historian_DataListener_Data">Data</a> is being populated on <a href="M_GSF_Historian_DataListener_Start">Start()</a>up.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_ListenerStarted">ListenerStarted</a></td><td>
Occurs when the <a href="T_GSF_Historian_DataListener">DataListener</a> has started.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_ListenerStarting">ListenerStarting</a></td><td>
Occurs when the <a href="T_GSF_Historian_DataListener">DataListener</a> is starting up.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_ListenerStopped">ListenerStopped</a></td><td>
Occurs when <a href="T_GSF_Historian_DataListener">DataListener</a> has stopped.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_ListenerStopping">ListenerStopping</a></td><td>
Occurs when the <a href="T_GSF_Historian_DataListener">DataListener</a> is being stopped.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_SocketConnected">SocketConnected</a></td><td>
Occurs when the underlying <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> connection for receiving time-series data is established.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_SocketConnecting">SocketConnecting</a></td><td>
Occurs when the underlying <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> connection for receiving time-series data is being attempted.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_DataListener_SocketDisconnected">SocketDisconnected</a></td><td>
Occurs when the underlying <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> connection for receiving time-series data is terminated.</td></tr></table>&nbsp;
<a href="#datalistener-events">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Historian_DataListener">DataListener Class</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />
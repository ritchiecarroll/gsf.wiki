# IClient Events
 

The <a href="T_GSF_Communication_IClient">IClient</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ConnectionAttempt">ConnectionAttempt</a></td><td>
Occurs when client is attempting connection to the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ConnectionEstablished">ConnectionEstablished</a></td><td>
Occurs when client connection to the server is established.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ConnectionException">ConnectionException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered during connection attempt to the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ConnectionTerminated">ConnectionTerminated</a></td><td>
Occurs when client connection to the server is terminated.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ISupportLifecycle_Disposed">Disposed</a></td><td>
Raised after the source object has been properly disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ReceiveData">ReceiveData</a></td><td>
Occurs when unprocessed data has been received from the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ReceiveDataComplete">ReceiveDataComplete</a></td><td>
Occurs when data received from the server has been processed and is ready for consumption.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_ReceiveDataException">ReceiveDataException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when receiving data from the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_SendDataComplete">SendDataComplete</a></td><td>
Occurs when the client has successfully sent data to the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_SendDataException">SendDataException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered when sending data to the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_SendDataStart">SendDataStart</a></td><td>
Occurs when the client begins sending data to the server.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Communication_IClient_UnhandledUserException">UnhandledUserException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered in a user-defined function via an event dispatch.</td></tr></table>&nbsp;
<a href="#iclient-events">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Communication_IClient">IClient Interface</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />
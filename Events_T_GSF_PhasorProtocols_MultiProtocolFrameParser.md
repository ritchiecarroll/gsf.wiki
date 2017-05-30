# MultiProtocolFrameParser Events
 

The <a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_BufferParsed">BufferParsed</a></td><td>
Occurs when buffer parsing has completed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ConfigurationChanged">ConfigurationChanged</a></td><td>
Occurs when a device sends a notification that its configuration has changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionAttempt">ConnectionAttempt</a></td><td>
Occurs when <a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser</a> is attempting connection to a device.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionEstablished">ConnectionEstablished</a></td><td>
Occurs when <a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser</a> has established a connection to a device.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionException">ConnectionException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered during connection attempt to a device.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionTerminated">ConnectionTerminated</a></td><td>
Occurs when device connection has been terminated.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ExceededParsingExceptionThreshold">ExceededParsingExceptionThreshold</a></td><td>
Occurs when number of parsing exceptions exceed <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_AllowedParsingExceptions">AllowedParsingExceptions</a> during <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ParsingExceptionWindow">ParsingExceptionWindow</a>.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ParsingException">ParsingException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while parsing the data stream.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ReceivedCommandFrame">ReceivedCommandFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ReceivedConfigurationFrame">ReceivedConfigurationFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ReceivedDataFrame">ReceivedDataFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ReceivedFrameBufferImage">ReceivedFrameBufferImage</a></td><td>
Occurs when a frame buffer image has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ReceivedFrameImage">ReceivedFrameImage</a></td><td>
Occurs when a frame image has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ReceivedHeaderFrame">ReceivedHeaderFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ReceivedUndeterminedFrame">ReceivedUndeterminedFrame</a></td><td>
Occurs when an undetermined <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_SentCommandFrame">SentCommandFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> is sent to a device.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ServerStarted">ServerStarted</a></td><td>
Occurs when the <a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser</a> is setup as a listening connection and server connection has been started.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ServerStopped">ServerStopped</a></td><td>
Occurs when the <a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser</a> is setup as a listening connection and server connection has been stopped.</td></tr></table>&nbsp;
<a href="#multiprotocolframeparser-events">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />
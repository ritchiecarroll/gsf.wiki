# IFrameParser Interface
 

Represents a protocol independent representation of a frame parser.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IFrameParser : <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Interface IFrameParser
	Inherits <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public interface class IFrameParser : <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type IFrameParser =  
    interface
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IFrameParser = function();
GSF.PhasorProtocols.IFrameParser.createInterface('GSF.PhasorProtocols.IFrameParser');
```

The IFrameParser type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a></td><td>
Gets or sets flags that determine if check-sums for specified frames should be validated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_ConfigurationFrame">ConfigurationFrame</a></td><td>
Gets or sets current <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> used for parsing <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>'s encountered in the data stream from a device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_ConnectionParameters">ConnectionParameters</a></td><td>
Gets or sets any connection specific <a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a> that may be needed for parsing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the data parser is currently enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Name">Name</a></td><td>
Gets the name of the object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_QueuedBuffers">QueuedBuffers</a></td><td>
Gets the total number of buffers that are currently queued for processing, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_QueuedOutputs">QueuedOutputs</a></td><td>
Gets the total number of frames that are currently queued for publication, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_RedundantFramesPerPacket">RedundantFramesPerPacket</a></td><td>
Gets the number of redundant frames in each packet.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Status">Status</a></td><td>
Gets the current status details about object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.</td></tr></table>&nbsp;
<a href="#iframeparser-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IFrameParser_Parse">Parse</a></td><td>
Writes a sequence of bytes onto the <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a> stream for parsing.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IFrameParser_Start">Start</a></td><td>
Start the streaming data parser.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IFrameParser_Stop">Stop</a></td><td>
Stops the streaming data parser.</td></tr></table>&nbsp;
<a href="#iframeparser-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IFrameParser_BufferParsed">BufferParsed</a></td><td>
Occurs when buffer parsing has completed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IFrameParser_ConfigurationChanged">ConfigurationChanged</a></td><td>
Occurs when a device sends a notification that its configuration has changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IFrameParser_ParsingException">ParsingException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while attempting to parse data.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IFrameParser_ReceivedCommandFrame">ReceivedCommandFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IFrameParser_ReceivedConfigurationFrame">ReceivedConfigurationFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IFrameParser_ReceivedDataFrame">ReceivedDataFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IFrameParser_ReceivedFrameBufferImage">ReceivedFrameBufferImage</a></td><td>
Occurs when a frame buffer image has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IFrameParser_ReceivedFrameImage">ReceivedFrameImage</a></td><td>
Occurs when a frame image has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IFrameParser_ReceivedHeaderFrame">ReceivedHeaderFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IFrameParser_ReceivedUndeterminedFrame">ReceivedUndeterminedFrame</a></td><td>
Occurs when an undetermined <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> has been received.</td></tr></table>&nbsp;
<a href="#iframeparser-interface">Back to Top</a>

## Remarks
This interface allows protocol specific frame parsers to be handled abstractly by the <a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser</a>.

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />
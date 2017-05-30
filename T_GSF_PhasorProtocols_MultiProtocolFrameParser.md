# MultiProtocolFrameParser Class
 

Protocol independent frame parser.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PhasorProtocols.MultiProtocolFrameParser<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public sealed class MultiProtocolFrameParser : <a href="T_GSF_PhasorProtocols_IFrameParser">IFrameParser</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public NotInheritable Class MultiProtocolFrameParser
	Implements <a href="T_GSF_PhasorProtocols_IFrameParser">IFrameParser</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class MultiProtocolFrameParser sealed : <a href="T_GSF_PhasorProtocols_IFrameParser">IFrameParser</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type MultiProtocolFrameParser =  
    class
        interface <a href="T_GSF_PhasorProtocols_IFrameParser">IFrameParser</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.MultiProtocolFrameParser = function();

Type.createClass(
	'GSF.PhasorProtocols.MultiProtocolFrameParser',
	null,
	<a href="T_GSF_PhasorProtocols_IFrameParser">GSF.PhasorProtocols.IFrameParser</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The MultiProtocolFrameParser type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_MultiProtocolFrameParser__ctor">MultiProtocolFrameParser</a></td><td>
Creates a new MultiProtocolFrameParser using the default settings.</td></tr></table>&nbsp;
<a href="#multiprotocolframeparser-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_AllowedParsingExceptions">AllowedParsingExceptions</a></td><td>
Gets or sets number of parsing exceptions allowed during <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ParsingExceptionWindow">ParsingExceptionWindow</a> before connection is reset.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_AutoRepeatCapturedPlayback">AutoRepeatCapturedPlayback</a></td><td>
Gets or sets a flag that determines if a file used for replaying data should be restarted at the beginning once it has been completed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_AutoStartDataParsingSequence">AutoStartDataParsingSequence</a></td><td>
Gets or sets flag to automatically send the ConfigFrame2 and EnableRealTimeData command frames used to start a typical data parsing sequence.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_BitRate">BitRate</a></td><td>
Gets the calculated bit rate (i.e., bits per second (bps)) based on data received from device connection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_BufferSize">BufferSize</a></td><td>
Gets or sets the size of the buffer used by the MultiProtocolFrameParser for sending and receiving data from a device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ByteRate">ByteRate</a></td><td>
Gets the calculated byte rate (i.e., bytes per second) based on data received from device connection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_CalculatedFrameRate">CalculatedFrameRate</a></td><td>
Gets the calculated frame rate (i.e., frames per second) based on data received from device connection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a></td><td>
Gets or sets flags that determine if check-sums for specified frames should be validated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_CommandChannelServerUri">CommandChannelServerUri</a></td><td>
Gets the server URI of the command channel connection, or `null` if not connected.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ConfigurationFrame">ConfigurationFrame</a></td><td>
Gets or sets current <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> used for parsing <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>'s encountered in the data stream from a device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ConfiguredFrameRate">ConfiguredFrameRate</a></td><td>
Gets the configured frame rate as reported by the connected device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionInfo">ConnectionInfo</a></td><td>
Gets a string representing connectivity information.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionIsListener">ConnectionIsListener</a></td><td>
Gets flag that determines if the connection type is a TCP server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionIsMulticast">ConnectionIsMulticast</a></td><td>
Gets flag that determines if the connection type is multicast.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionParameters">ConnectionParameters</a></td><td>
Gets or sets any connection specific <a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a> that may be applicable for the current <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_PhasorProtocol">PhasorProtocol</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionString">ConnectionString</a></td><td>
Gets or sets the key/value pair based connection information required by the MultiProtocolFrameParser to connect to a device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionTime">ConnectionTime</a></td><td>
Gets total time connection has been active.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionType">ConnectionType</a></td><td>
Gets the connection type (Active, Passive or Hybrid) based on defined channels and transport selections.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_DataChannelIsServerBased">DataChannelIsServerBased</a></td><td>
Gets a boolean value that determines if data channel is defined as a server based connection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_DataChannelServerUri">DataChannelServerUri</a></td><td>
Gets the server URI of the data channel connection, or `null` if not connected.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_DefinedFrameRate">DefinedFrameRate</a></td><td>
Gets or sets desired frame rate to use for maintaining captured frame replay timing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_DeviceID">DeviceID</a></td><td>
Gets or sets the device identification code often needed to establish a connection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_DeviceSupportsCommands">DeviceSupportsCommands</a></td><td>
Gets or sets flag that determines if a device supports commands.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the MultiProtocolFrameParser is currently enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_InjectSimulatedTimestamp">InjectSimulatedTimestamp</a></td><td>
Gets or sets flag indicating whether or not to inject local system time into parsed data frames.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_IsConnected">IsConnected</a></td><td>
Gets a flag that determines if the currently selected <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_TransportProtocol">TransportProtocol</a> is connected.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_IsIEEEProtocol">IsIEEEProtocol</a></td><td>
Gets a flag that determines if the currently selected <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_PhasorProtocol">PhasorProtocol</a> is an IEEE standard protocol.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_KeepCommandChannelOpen">KeepCommandChannelOpen</a></td><td>
Gets or sets flag that determines whether to keep the command channel open after the initial startup sequence.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_MaximumConnectionAttempts">MaximumConnectionAttempts</a></td><td>
Gets or sets the maximum number of times the MultiProtocolFrameParser will attempt to connect to a device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_MegaBitRate">MegaBitRate</a></td><td>
Gets the calculated megabits per second (Mbps) rate based on data received from device connection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_Name">Name</a></td><td>
Gets a descriptive name for a device connection that includes <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_SourceName">SourceName</a>, if provided.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ParsingExceptionWindow">ParsingExceptionWindow</a></td><td>
Gets or sets time duration, in <a href="T_GSF_Ticks">Ticks</a>, to monitor parsing exceptions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_PhasorProtocol">PhasorProtocol</a></td><td>
Gets or sets <a href="T_GSF_PhasorProtocols_PhasorProtocol">PhasorProtocol</a> to use with this MultiProtocolFrameParser.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_QueuedBuffers">QueuedBuffers</a></td><td>
Gets the total number of buffers that are currently queued for processing, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_QueuedOutputs">QueuedOutputs</a></td><td>
Gets the total number of frames that are currently queued for publication, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_RedundantFramesPerPacket">RedundantFramesPerPacket</a></td><td>
Gets the number of redundant frames in each packet.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_SkipDisableRealTimeData">SkipDisableRealTimeData</a></td><td>
Gets or sets flag to skip automatic disabling of the real-time data stream on shutdown or startup.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_SourceName">SourceName</a></td><td>
Gets or sets a descriptive name for a device connection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_Status">Status</a></td><td>
Gets current descriptive status of the MultiProtocolFrameParser.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_TotalBytesReceived">TotalBytesReceived</a></td><td>
Gets total number of bytes that have been received from a device so far.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_TotalCrcExceptions">TotalCrcExceptions</a></td><td>
Gets total number of CRC exceptions encountered from device so far.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_TotalFramesReceived">TotalFramesReceived</a></td><td>
Gets total number of frames that have been received from a device so far.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_TotalMissingFrames">TotalMissingFrames</a></td><td>
Gets total number of frames that were missing from device so far.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_TransportProtocol">TransportProtocol</a></td><td>
Gets or sets <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_TransportProtocol">TransportProtocol</a> to use with this MultiProtocolFrameParser.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_UseHighResolutionInputTimer">UseHighResolutionInputTimer</a></td><td>
Gets or sets flag that determines if a high-resolution precision timer should be used for file based input.</td></tr></table>&nbsp;
<a href="#multiprotocolframeparser-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_MultiProtocolFrameParser_Dispose">Dispose</a></td><td>
Releases all the resources used by the MultiProtocolFrameParser object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_MultiProtocolFrameParser_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the MultiProtocolFrameParser object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_MultiProtocolFrameParser_ResetTotalBytesReceived">ResetTotalBytesReceived</a></td><td>
Resets the value for the <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_TotalBytesReceived">TotalBytesReceived</a> statistic.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_MultiProtocolFrameParser_SendDeviceCommand">SendDeviceCommand</a></td><td>
Sends the specified <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> to the remote device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_MultiProtocolFrameParser_SendRawDeviceCommand">SendRawDeviceCommand</a></td><td>
Sends the specified raw command to the remote device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_MultiProtocolFrameParser_Start">Start</a></td><td>
Starts the MultiProtocolFrameParser.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_MultiProtocolFrameParser_Stop">Stop</a></td><td>
Stops the MultiProtocolFrameParser.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_MultiProtocolFrameParser_TryInitializeFrameParser">TryInitializeFrameParser</a></td><td>
Attempts to initialize the protocol specific frame parser.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_MultiProtocolFrameParser_Write">Write</a></td><td>
Writes data directly to the frame parsing engine buffer.</td></tr></table>&nbsp;
<a href="#multiprotocolframeparser-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_BufferParsed">BufferParsed</a></td><td>
Occurs when buffer parsing has completed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ConfigurationChanged">ConfigurationChanged</a></td><td>
Occurs when a device sends a notification that its configuration has changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionAttempt">ConnectionAttempt</a></td><td>
Occurs when MultiProtocolFrameParser is attempting connection to a device.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionEstablished">ConnectionEstablished</a></td><td>
Occurs when MultiProtocolFrameParser has established a connection to a device.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ConnectionException">ConnectionException</a></td><td>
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
Occurs when the MultiProtocolFrameParser is setup as a listening connection and server connection has been started.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_MultiProtocolFrameParser_ServerStopped">ServerStopped</a></td><td>
Occurs when the MultiProtocolFrameParser is setup as a listening connection and server connection has been stopped.</td></tr></table>&nbsp;
<a href="#multiprotocolframeparser-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_MultiProtocolFrameParser_DefaultAllowedParsingExceptions">DefaultAllowedParsingExceptions</a></td><td>
Specifies the default value for the <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_AllowedParsingExceptions">AllowedParsingExceptions</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_MultiProtocolFrameParser_DefaultAutoStartDataParsingSequence">DefaultAutoStartDataParsingSequence</a></td><td>
Specifies the default value for the <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_AutoStartDataParsingSequence">AutoStartDataParsingSequence</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_MultiProtocolFrameParser_DefaultBufferSize">DefaultBufferSize</a></td><td>
Specifies the default value for the <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_BufferSize">BufferSize</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_MultiProtocolFrameParser_DefaultDefinedFrameRate">DefaultDefinedFrameRate</a></td><td>
Specifies the default value for the <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_DefinedFrameRate">DefinedFrameRate</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_MultiProtocolFrameParser_DefaultMaximumConnectionAttempts">DefaultMaximumConnectionAttempts</a></td><td>
Specifies the default value for the <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_MaximumConnectionAttempts">MaximumConnectionAttempts</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_MultiProtocolFrameParser_DefaultParsingExceptionWindow">DefaultParsingExceptionWindow</a></td><td>
Specifies the default value for the <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_ParsingExceptionWindow">ParsingExceptionWindow</a> property.</td></tr></table>&nbsp;
<a href="#multiprotocolframeparser-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#multiprotocolframeparser-class">Back to Top</a>

## Remarks
This class takes all protocol frame parsing implementations and reduces them to a single simple-to-use class exposing all data through abstract interfaces (e.g., IConfigurationFrame, IDataFrame, etc.) - this way new protocol implementations can be added without adversely affecting consuming code. Additionally, this class implements a variety of transport options (e.g., TCP, UDP, Serial, etc.) and hides the complexities of this connectivity and internally pushes all data received from the selected transport protocol to the selected phasor parsing protocol.

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />
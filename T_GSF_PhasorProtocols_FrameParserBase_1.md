# FrameParserBase(*TFrameIdentifier*) Class
 

Represents a frame parser that defines the basic functionality for a protocol to parse a binary data stream and return the parsed data via events.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Parsing_BinaryImageParserBase">GSF.Parsing.BinaryImageParserBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Parsing_FrameImageParserBase_2">GSF.Parsing.FrameImageParserBase</a>(*TFrameIdentifier*, <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a>(<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, *TFrameIdentifier*))<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">GSF.Parsing.MultiSourceFrameImageParserBase</a>(<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, *TFrameIdentifier*, <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a>(<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, *TFrameIdentifier*))<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.FrameParserBase(TFrameIdentifier)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="#inheritance-hierarchy">More...</a>
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class FrameParserBase<TFrameIdentifier> : <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase</a><<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, TFrameIdentifier, <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a><<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, TFrameIdentifier>>, 
	<a href="T_GSF_PhasorProtocols_IFrameParser">IFrameParser</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>

```

**VB**<br />
``` VB
Public MustInherit Class FrameParserBase(Of TFrameIdentifier)
	Inherits <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase</a>(Of <a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, TFrameIdentifier, <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a>(Of <a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, TFrameIdentifier))
	Implements <a href="T_GSF_PhasorProtocols_IFrameParser">IFrameParser</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
generic<typename TFrameIdentifier>
public ref class FrameParserBase abstract : public <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase</a><<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, TFrameIdentifier, <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a><<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, TFrameIdentifier>^>, 
	<a href="T_GSF_PhasorProtocols_IFrameParser">IFrameParser</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type FrameParserBase<'TFrameIdentifier> =  
    class
        inherit <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase</a><<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, 'TFrameIdentifier, <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a><<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, 'TFrameIdentifier>>
        interface <a href="T_GSF_PhasorProtocols_IFrameParser">IFrameParser</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TFrameIdentifier</dt><dd>Frame type identifier used to distinguish frames.</dd></dl>&nbsp;
The FrameParserBase(TFrameIdentifier) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_FrameParserBase_1__ctor">FrameParserBase(TFrameIdentifier)</a></td><td>
Creates a new FrameParserBase(TFrameIdentifier).</td></tr></table>&nbsp;
<a href="#frameparserbase(*tframeidentifier*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_CanRead">CanRead</a></td><td>
Gets a value indicating whether the current stream supports reading.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_CanSeek">CanSeek</a></td><td>
Gets a value indicating whether the current stream supports seeking.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/e1393y88" target="_blank">CanTimeout</a></td><td>
Gets a value that determines whether the current stream can time out.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_CanWrite">CanWrite</a></td><td>
Gets a value indicating whether the current stream supports writing.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a></td><td>
Gets or sets flags that determine if check-sums for specified frames should be validated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_ConfigurationFrame">ConfigurationFrame</a></td><td>
Gets or sets current <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> used for parsing <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>'s encountered in the data stream from a device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_ConnectionParameters">ConnectionParameters</a></td><td>
Gets or sets any connection specific <a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a> that may be needed for parsing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_FrameImageParserBase_2_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the frame image parser is currently enabled.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_Length">Length</a></td><td>
The parser is designed as a write only stream, so this method is not implemented.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_Name">Name</a></td><td>
Gets the name of <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_Position">Position</a></td><td>
The parser is designed as a write only stream, so this method is not implemented.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_ProtocolSyncBytes">ProtocolSyncBytes</a></td><td>
Gets or sets synchronization bytes for this parsing implementation, if used.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_ProtocolUsesSyncBytes">ProtocolUsesSyncBytes</a></td><td>
Gets flag that determines if this protocol parsing implementation uses synchronization bytes.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_MultiSourceFrameImageParserBase_3_QueuedBuffers">QueuedBuffers</a></td><td>
Gets the total number of buffers that are currently queued for processing, if any.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_FrameImageParserBase_2_QueuedOutputs">QueuedOutputs</a></td><td>
Gets the total number of parsed outputs that are currently queued for publication, if any.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7c9eh21k" target="_blank">ReadTimeout</a></td><td>
Gets or sets a value, in miliseconds, that determines how long the stream will attempt to read before timing out.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_RedundantFramesPerPacket">RedundantFramesPerPacket</a></td><td>
Gets the number of redundant frames in each packet.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_RunTime">RunTime</a></td><td>
Gets the total amount of time, in seconds, that the <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a> has been active.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_Status">Status</a></td><td>
Gets current descriptive status of the FrameParserBase(TFrameIdentifier).
 (Overrides <a href="P_GSF_Parsing_FrameImageParserBase_2_Status">FrameImageParserBase(TTypeIdentifier, TOutputType).Status</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_TotalProcessedBuffers">TotalProcessedBuffers</a></td><td>
Gets the total number of buffer images processed so far.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_ValidateCommandFrameCheckSum">ValidateCommandFrameCheckSum</a></td><td>
Gets flag based on <a href="P_GSF_PhasorProtocols_FrameParserBase_1_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> property that determines if command frames are selected for check-sum validation.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_ValidateConfigurationFrameCheckSum">ValidateConfigurationFrameCheckSum</a></td><td>
Gets flag based on <a href="P_GSF_PhasorProtocols_FrameParserBase_1_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> property that determines if configuration frames are selected for check-sum validation.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_ValidateDataFrameCheckSum">ValidateDataFrameCheckSum</a></td><td>
Gets flag based on <a href="P_GSF_PhasorProtocols_FrameParserBase_1_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> property that determines if data frames are selected for check-sum validation.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_ValidateHeaderFrameCheckSum">ValidateHeaderFrameCheckSum</a></td><td>
Gets flag based on <a href="P_GSF_PhasorProtocols_FrameParserBase_1_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> property that determines if header frames are selected for check-sum validation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/47k15968" target="_blank">WriteTimeout</a></td><td>
Gets or sets a value, in miliseconds, that determines how long the stream will attempt to write before timing out.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr></table>&nbsp;
<a href="#frameparserbase(*tframeidentifier*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1atfd1k6" target="_blank">BeginRead</a></td><td>
Begins an asynchronous read operation. (Consider using <a href="http://msdn2.microsoft.com/en-us/library/hh137813" target="_blank">ReadAsync(Byte[], Int32, Int32)</a> instead; see the Remarks section.)
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/yhk84w80" target="_blank">BeginWrite</a></td><td>
Begins an asynchronous write operation. (Consider using <a href="http://msdn2.microsoft.com/en-us/library/hh158629" target="_blank">WriteAsync(Byte[], Int32, Int32)</a> instead; see the Remarks section.)
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4sa733cf" target="_blank">Close</a></td><td>
Closes the current stream and releases any resources (such as sockets and file handles) associated with the current stream. Instead of calling this method, ensure that the stream is properly disposed.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd782932" target="_blank">CopyTo(Stream)</a></td><td>
Reads the bytes from the current stream and writes them to another stream.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd783870" target="_blank">CopyTo(Stream, Int32)</a></td><td>
Reads the bytes from the current stream and writes them to another stream, using a specified buffer size.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh159084" target="_blank">CopyToAsync(Stream)</a></td><td>
Asynchronously reads the bytes from the current stream and writes them to another stream.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh137801" target="_blank">CopyToAsync(Stream, Int32)</a></td><td>
Asynchronously reads the bytes from the current stream and writes them to another stream, using a specified buffer size.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh158751" target="_blank">CopyToAsync(Stream, Int32, CancellationToken)</a></td><td>
Asynchronously reads the bytes from the current stream and writes them to another stream, using a specified buffer size and cancellation token.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/sk94aky6" target="_blank">CreateWaitHandle</a></td><td> **Obsolete. **
Allocates a <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms227422" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_FrameParserBase_1_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the FrameParserBase(TFrameIdentifier) object and optionally releases the managed resources.
 (Overrides <a href="M_GSF_Parsing_FrameImageParserBase_2_Dispose">FrameImageParserBase(TTypeIdentifier, TOutputType).Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/h3w78864" target="_blank">EndRead</a></td><td>
Waits for the pending asynchronous read to complete. (Consider using <a href="http://msdn2.microsoft.com/en-us/library/hh137813" target="_blank">ReadAsync(Byte[], Int32, Int32)</a> instead; see the Remarks section.)
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wdw3d87b" target="_blank">EndWrite</a></td><td>
Ends an asynchronous write operation. (Consider using <a href="http://msdn2.microsoft.com/en-us/library/hh158629" target="_blank">WriteAsync(Byte[], Int32, Int32)</a> instead; see the Remarks section.)
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_BinaryImageParserBase_Flush">Flush</a></td><td>
When overridden in a derived class, clears all buffers for this stream and causes any buffered data to be written to the underlying device.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh193384" target="_blank">FlushAsync()</a></td><td>
Asynchronously clears all buffers for this stream and causes any buffered data to be written to the underlying device.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh138277" target="_blank">FlushAsync(CancellationToken)</a></td><td>
Asynchronously clears all buffers for this stream, causes any buffered data to be written to the underlying device, and monitors cancellation requests.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd383692" target="_blank">ObjectInvariant</a></td><td> **Obsolete. **
Provides support for a <a href="http://msdn2.microsoft.com/en-us/library/dd412891" target="_blank">Contract</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageParserBase_OnBufferParsed">OnBufferParsed</a></td><td>
Raises the <a href="E_GSF_Parsing_BinaryImageParserBase_BufferParsed">BufferParsed</a> event.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_FrameParserBase_1_OnConfigurationChanged">OnConfigurationChanged</a></td><td>
Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ConfigurationChanged">ConfigurationChanged</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_OnDataDiscarded">OnDataDiscarded</a></td><td>
Raises the <a href="E_GSF_Parsing_BinaryImageParserBase_DataDiscarded">DataDiscarded</a> event.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_OnDataParsed">OnDataParsed</a></td><td>
Raises the <a href="E_GSF_Parsing_FrameImageParserBase_2_DataParsed">DataParsed</a> event.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_FrameImageParserBase_2_OnDuplicateTypeHandlerEncountered">OnDuplicateTypeHandlerEncountered</a></td><td>
Raises the <a href="E_GSF_Parsing_FrameImageParserBase_2_DuplicateTypeHandlerEncountered">DuplicateTypeHandlerEncountered</a> event.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_FrameImageParserBase_2_OnOutputTypeNotFound">OnOutputTypeNotFound</a></td><td>
Raises the <a href="E_GSF_Parsing_FrameImageParserBase_2_OutputTypeNotFound">OutputTypeNotFound</a> event.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_BinaryImageParserBase_OnParsingException">OnParsingException</a></td><td>
Raises the <a href="E_GSF_Parsing_BinaryImageParserBase_ParsingException">ParsingException</a> event.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_FrameParserBase_1_OnReceivedChannelFrame">OnReceivedChannelFrame</a></td><td>
Casts the parsed <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> to its specific implementation (i.e., <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>, <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>, <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> or <a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a>).</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_FrameParserBase_1_OnReceivedCommandFrame">OnReceivedCommandFrame</a></td><td>
Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedCommandFrame">ReceivedCommandFrame</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_FrameParserBase_1_OnReceivedConfigurationFrame">OnReceivedConfigurationFrame</a></td><td>
Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedConfigurationFrame">ReceivedConfigurationFrame</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_FrameParserBase_1_OnReceivedDataFrame">OnReceivedDataFrame</a></td><td>
Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedDataFrame">ReceivedDataFrame</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_FrameParserBase_1_OnReceivedFrameBufferImage">OnReceivedFrameBufferImage</a></td><td>
Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameImage">ReceivedFrameImage</a> and <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameBufferImage">ReceivedFrameBufferImage</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_FrameParserBase_1_OnReceivedHeaderFrame">OnReceivedHeaderFrame</a></td><td>
Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedHeaderFrame">ReceivedHeaderFrame</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_FrameParserBase_1_OnReceivedUndeterminedFrame">OnReceivedUndeterminedFrame</a></td><td>
Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedUndeterminedFrame">ReceivedUndeterminedFrame</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_OnSourceDataParsed">OnSourceDataParsed</a></td><td>
Raises the <a href="E_GSF_Parsing_MultiSourceFrameImageParserBase_3_SourceDataParsed">SourceDataParsed</a> event.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_FrameParserBase_1_OnUnknownFrameTypeEncountered">OnUnknownFrameTypeEncountered</a></td><td>
Handles unknown frame types.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_Parse">Parse(ISupportBinaryImage)</a></td><td> **Obsolete. **
Not implemented. Consumers should call the <a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_Parse_1">Parse(TSourceIdentifier, ISupportBinaryImage)</a> method instead to make sure data source source ID gets tracked with data buffer.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_Parse_1">Parse(TSourceIdentifier, ISupportBinaryImage)</a></td><td>
Queues the object implementing the <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> interface, from the specified data source, onto the stream for parsing.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_Parse_2">Parse(TSourceIdentifier, Byte[])</a></td><td>
Queues a sequence of bytes, from the specified data source, onto the stream for parsing.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_Parse_3">Parse(TSourceIdentifier, Byte[], Int32, Int32)</a></td><td>
Queues a sequence of bytes, from the specified data source, onto the stream for parsing.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_FrameImageParserBase_2_ParseCommonHeader">ParseCommonHeader</a></td><td>
Parses a common header instance that implements <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader(TTypeIdentifier)</a> for the output type represented in the binary image.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_FrameImageParserBase_2_ParseFrame">ParseFrame</a></td><td>
Output type specific frame parsing algorithm.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_FrameImageParserBase_2_PublishParsedOutput">PublishParsedOutput</a></td><td><a href="T_GSF_Collections_AsyncQueue_1">AsyncQueue(T)</a> handler used to publish queued outputs.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_PurgeBuffer">PurgeBuffer</a></td><td>
Clears the internal buffer of unparsed data received from the specified *source*.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_BinaryImageParserBase_Read">Read</a></td><td>
The parser is designed as a write only stream, so this method is not implemented.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh137813" target="_blank">ReadAsync(Byte[], Int32, Int32)</a></td><td>
Asynchronously reads a sequence of bytes from the current stream and advances the position within the stream by the number of bytes read.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh193669" target="_blank">ReadAsync(Byte[], Int32, Int32, CancellationToken)</a></td><td>
Asynchronously reads a sequence of bytes from the current stream, advances the position within the stream by the number of bytes read, and monitors cancellation requests.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/5k3tk84z" target="_blank">ReadByte</a></td><td>
Reads a byte from the stream and advances the position within the stream by one byte, or returns -1 if at the end of the stream.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_BinaryImageParserBase_Seek">Seek</a></td><td>
The parser is designed as a write only stream, so this method is not implemented.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_BinaryImageParserBase_SetLength">SetLength</a></td><td>
The parser is designed as a write only stream, so this method is not implemented.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_Start">Start()</a></td><td>
Start the streaming data parser.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_Start_1">Start(IEnumerable(Type))</a></td><td>
Starts the data parser given the specified type implementations.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_BinaryImageParserBase_Stop">Stop</a></td><td>
Stops the streaming data parser.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_Write">Write</a></td><td> **Obsolete. **
Not implemented. Consumers should call the <a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_Parse_3">Parse(TSourceIdentifier, Byte[], Int32, Int32)</a> method instead to make sure data source source ID gets tracked with data buffer.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh158629" target="_blank">WriteAsync(Byte[], Int32, Int32)</a></td><td>
Asynchronously writes a sequence of bytes to the current stream and advances the current position within this stream by the number of bytes written.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hh137799" target="_blank">WriteAsync(Byte[], Int32, Int32, CancellationToken)</a></td><td>
Asynchronously writes a sequence of bytes to the current stream, advances the current position within this stream by the number of bytes written, and monitors cancellation requests.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/015bdtez" target="_blank">WriteByte</a></td><td>
Writes a byte to the current position in the stream and advances the position within the stream by one byte.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr></table>&nbsp;
<a href="#frameparserbase(*tframeidentifier*)-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_BinaryImageParserBase_BufferParsed">BufferParsed</a></td><td>
Occurs when buffer parsing has completed.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ConfigurationChanged">ConfigurationChanged</a></td><td>
Occurs when a device sends a notification that its configuration has changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_BinaryImageParserBase_DataDiscarded">DataDiscarded</a></td><td>
Occurs when data image fails deserialized due to an exception.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_FrameImageParserBase_2_DataParsed">DataParsed</a></td><td>
Occurs when a data image is deserialized successfully to one of the output types that the data image represents.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_FrameImageParserBase_2_DuplicateTypeHandlerEncountered">DuplicateTypeHandlerEncountered</a></td><td>
Occurs when more than one type has been defined that can deserialize the specified output type.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_FrameImageParserBase_2_OutputTypeNotFound">OutputTypeNotFound</a></td><td>
Occurs when matching an output type for deserializing the data image could not be found.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_BinaryImageParserBase_ParsingException">ParsingException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while attempting to parse data.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedCommandFrame">ReceivedCommandFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedConfigurationFrame">ReceivedConfigurationFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedDataFrame">ReceivedDataFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameBufferImage">ReceivedFrameBufferImage</a></td><td>
Occurs when a frame image has been received, event includes buffer.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameImage">ReceivedFrameImage</a></td><td>
Occurs when a frame image has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedHeaderFrame">ReceivedHeaderFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedUndeterminedFrame">ReceivedUndeterminedFrame</a></td><td>
Occurs when an undetermined <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_MultiSourceFrameImageParserBase_3_SourceDataParsed">SourceDataParsed</a></td><td>
Occurs when a data image is deserialized successfully to one or more of the output types that the data image represents.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr></table>&nbsp;
<a href="#frameparserbase(*tframeidentifier*)-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Parsing_BinaryImageParserBase_StreamInitialized">StreamInitialized</a></td><td>
Tracks if data stream has been initialized.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td><a href="F_GSF_Parsing_BinaryImageParserBase_UnparsedBuffer">UnparsedBuffer</a></td><td>
Remaining unparsed buffer from last parsing execution, if any.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr></table>&nbsp;
<a href="#frameparserbase(*tframeidentifier*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Compress_3">Compress(CompressionStrength)</a></td><td>Overloaded.  
Compress a stream using specified compression strength.
 (Defined by <a href="T_GSF_IO_Compression_CompressionExtensions">CompressionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Compress_4">Compress(Stream, CompressionStrength, Action(ProcessProgress(Int64)))</a></td><td>Overloaded.  
Compress a stream onto given output stream using specified compression strength.
 (Defined by <a href="T_GSF_IO_Compression_CompressionExtensions">CompressionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_CopyStream">CopyStream</a></td><td>
Copies input <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> onto output <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_CopyTo">CopyTo</a></td><td>
Writes the contents of a stream to the provided stream.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Decompress_2">Decompress()</a></td><td>Overloaded.  
Decompress a stream.
 (Defined by <a href="T_GSF_IO_Compression_CompressionExtensions">CompressionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_Compression_CompressionExtensions_Decompress_3">Decompress(Stream, Action(ProcessProgress(Int64)))</a></td><td>Overloaded.  
Decompress a stream onto given output stream.
 (Defined by <a href="T_GSF_IO_Compression_CompressionExtensions">CompressionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Decrypt_4">Decrypt(Byte[], Byte[], CipherStrength)</a></td><td>Overloaded.  
Returns a stream of decrypted data for the given parameters.
 (Defined by <a href="T_GSF_Security_Cryptography_Cipher">Cipher</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Decrypt_5">Decrypt(Stream, Byte[], Byte[], CipherStrength, Action(ProcessProgress(Int64)))</a></td><td>Overloaded.  
Decrypts input stream onto output stream for the given parameters.
 (Defined by <a href="T_GSF_Security_Cryptography_Cipher">Cipher</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Data_DataSetExtensions_DeserializeToDataSet">DeserializeToDataSet</a></td><td>
Deserializes a <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_Data_DataSetExtensions">DataSetExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Encrypt_4">Encrypt(Byte[], Byte[], CipherStrength)</a></td><td>Overloaded.  
Returns a stream of encrypted data for the given parameters.
 (Defined by <a href="T_GSF_Security_Cryptography_Cipher">Cipher</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Encrypt_5">Encrypt(Stream, Byte[], Byte[], CipherStrength, Action(ProcessProgress(Int64)))</a></td><td>Overloaded.  
Encrypts input stream onto output stream for the given parameters.
 (Defined by <a href="T_GSF_Security_Cryptography_Cipher">Cipher</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Read7BitUInt32">Read7BitUInt32</a></td><td>
Reads the 7-bit encoded value from the stream.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadAll">ReadAll</a></td><td>
Reads all of the provided bytes. Will not return prematurely, but continue to execute a <a href="http://msdn2.microsoft.com/en-us/library/29tb55d8" target="_blank">Read(Byte[], Int32, Int32)</a> command until the entire *length* has been read.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadBoolean">ReadBoolean</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadBytes">ReadBytes()</a></td><td>Overloaded.  
Reads a byte array from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>. The number of bytes should be prefixed in the stream.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadBytes_1">ReadBytes(Int32)</a></td><td>Overloaded.  
Reads a byte array from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>. The number of bytes should be prefixed in the stream.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadChar">ReadChar</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadDateTime">ReadDateTime</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadDecimal">ReadDecimal</a></td><td>
Reads a decimal from the stream in Little Endian bytes.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadDouble">ReadDouble</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadGuid">ReadGuid</a></td><td>
Reads a Guid from the stream in Little Endian bytes.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadInt16">ReadInt16</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadInt32">ReadInt32</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadInt32Collection">ReadInt32Collection</a></td><td>
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadInt64">ReadInt64</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadNextByte">ReadNextByte</a></td><td>
Read a byte from the stream. Will throw an exception if the end of the stream has been reached.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadNullableString">ReadNullableString</a></td><td>
Reads a string from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> that was encoded in UTF8. Value can be null and is prefixed with a boolean.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadObject">ReadObject</a></td><td>
Reads an object from a stream.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadSByte">ReadSByte</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadSingle">ReadSingle</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadStream">ReadStream</a></td><td>
Reads entire <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> contents, and returns <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> array of data.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadString">ReadString</a></td><td>
Reads a string from a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> that was encoded in UTF8.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadStringCollection">ReadStringCollection</a></td><td>
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadUInt16">ReadUInt16</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadUInt32">ReadUInt32</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_ReadUInt64">ReadUInt64</a></td><td>
Reads the value from the stream in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_1">Write(Byte)</a></td><td>Overloaded.  
Writes the supplied *value* to  in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write">Write(Boolean)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_11">Write(SByte)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_8">Write(Int16)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_14">Write(UInt16)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_3">Write(Char)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_9">Write(Int32)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_15">Write(UInt32)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_12">Write(Single)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_10">Write(Int64)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_16">Write(UInt64)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_6">Write(Double)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_4">Write(DateTime)</a></td><td>Overloaded.  
Writes the supplied *value* to *stream* in little endian format.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_5">Write(Decimal)</a></td><td>Overloaded.  
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_7">Write(Guid)</a></td><td>Overloaded.  
Writes a guid in little endian bytes to the stream
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_2">Write(Byte[])</a></td><td>Overloaded.  
Writes the entire buffer to the *stream*
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_Write_13">Write(String)</a></td><td>Overloaded.  
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_WriteCollection_1">WriteCollection(ICollection(String))</a></td><td>Overloaded.  
Writes the supplied Collection to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_WriteCollection">WriteCollection(ICollection(Int32))</a></td><td>Overloaded.  
Writes the supplied Collection to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_WriteNullable">WriteNullable</a></td><td>
Writes the supplied string to a <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> in UTF8 encoding with a prefix if the value is null
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_WriteObject">WriteObject</a></td><td>
Encodes an object on a stream.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_IO_StreamExtensions_WriteWithLength">WriteWithLength</a></td><td>
Writes the supplied *value* to *stream* along with prefixing the length so it can be properly read as a unit.
 (Defined by <a href="T_GSF_IO_StreamExtensions">StreamExtensions</a>.)</td></tr></table>&nbsp;
<a href="#frameparserbase(*tframeidentifier*)-class">Back to Top</a>

## Remarks
Frame parsers are implemented as a write-only streams so that data can come from any source.<br /> See <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a> for more detail. Note that using the multi-source frame image parser base allows buffers to come in from different channels and still be parsed correctly.

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />

## Inheritance Hierarchy<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Parsing_BinaryImageParserBase">GSF.Parsing.BinaryImageParserBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Parsing_FrameImageParserBase_2">GSF.Parsing.FrameImageParserBase</a>(*TFrameIdentifier*, <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a>(<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, *TFrameIdentifier*))<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">GSF.Parsing.MultiSourceFrameImageParserBase</a>(<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, *TFrameIdentifier*, <a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage</a>(<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>, *TFrameIdentifier*))<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.FrameParserBase(TFrameIdentifier)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameParser">GSF.PhasorProtocols.BPAPDCstream.FrameParser</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_FNET_FrameParser">GSF.PhasorProtocols.FNET.FrameParser</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameParser">GSF.PhasorProtocols.IEC61850_90_5.FrameParser</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_IEEE1344_FrameParser">GSF.PhasorProtocols.IEEE1344.FrameParser</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameParser">GSF.PhasorProtocols.IEEEC37_118.FrameParser</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_Macrodyne_FrameParser">GSF.PhasorProtocols.Macrodyne.FrameParser</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_SelFastMessage_FrameParser">GSF.PhasorProtocols.SelFastMessage.FrameParser</a><br />
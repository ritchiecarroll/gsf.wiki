# IFrameImageParser(*TTypeIdentifier*, *TOutputType*) Interface
 

This interface represents a basic implementation of parsing functionality suitable for automating the parsing of a binary data stream represented as frames with common headers and returning the parsed data via an event.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IFrameImageParser<TTypeIdentifier, TOutputType> : <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>
where TOutputType : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a><TTypeIdentifier>

```

**VB**<br />
``` VB
Public Interface IFrameImageParser(Of TTypeIdentifier, TOutputType As {<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a>(Of TTypeIdentifier)})
	Inherits <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**C++**<br />
``` C++
generic<typename TTypeIdentifier, typename TOutputType>
where TOutputType : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a><TTypeIdentifier>
public interface class IFrameImageParser : <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**F#**<br />
``` F#
type IFrameImageParser<'TTypeIdentifier, 'TOutputType when 'TOutputType : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> and <a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage</a><'TTypeIdentifier>> =  
    interface
        interface <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TTypeIdentifier</dt><dd>Type of identifier used to distinguish output types.</dd><dt>TOutputType</dt><dd>Type of the interface or class used to represent outputs.</dd></dl>&nbsp;
The IFrameImageParser(TTypeIdentifier, TOutputType) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_IBinaryImageParser_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the data parser is currently enabled.
 (Inherited from <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Name">Name</a></td><td>
Gets the name of the object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Status">Status</a></td><td>
Gets the current status details about object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_IBinaryImageParser_TotalProcessedBuffers">TotalProcessedBuffers</a></td><td>
Gets the total number of buffer images processed so far.
 (Inherited from <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a>.)</td></tr></table>&nbsp;
<a href="#iframeimageparser(*ttypeidentifier*,-*toutputtype*)-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_IBinaryImageParser_Start">Start</a></td><td>
Start the streaming data parser.
 (Inherited from <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_IBinaryImageParser_Stop">Stop</a></td><td>
Stops the streaming data parser.
 (Inherited from <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_IBinaryImageParser_Write">Write</a></td><td>
Writes a sequence of bytes onto the <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a> stream for parsing.
 (Inherited from <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a>.)</td></tr></table>&nbsp;
<a href="#iframeimageparser(*ttypeidentifier*,-*toutputtype*)-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_IBinaryImageParser_DataDiscarded">DataDiscarded</a></td><td>
Occurs when data image fails deserialization due to an exception.
 (Inherited from <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_IFrameImageParser_2_DataParsed">DataParsed</a></td><td>
Occurs when a data image is deserialized successfully to one of the output types that the data image represents.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_IFrameImageParser_2_OutputTypeNotFound">OutputTypeNotFound</a></td><td>
Occurs when matching a output type for deserializing the data image cound not be found.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_IBinaryImageParser_ParsingException">ParsingException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while attempting to parse data.
 (Inherited from <a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a>.)</td></tr></table>&nbsp;
<a href="#iframeimageparser(*ttypeidentifier*,-*toutputtype*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
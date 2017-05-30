# IBinaryImageParser Interface
 

This interface represents the protocol independent representation of a streaming data parser.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IBinaryImageParser : <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**VB**<br />
``` VB
Public Interface IBinaryImageParser
	Inherits <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**C++**<br />
``` C++
public interface class IBinaryImageParser : <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**F#**<br />
``` F#
type IBinaryImageParser =  
    interface
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Parsing.IBinaryImageParser = function();
GSF.Parsing.IBinaryImageParser.createInterface('GSF.Parsing.IBinaryImageParser');
```

The IBinaryImageParser type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_IBinaryImageParser_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the data parser is currently enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Name">Name</a></td><td>
Gets the name of the object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Status">Status</a></td><td>
Gets the current status details about object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_IBinaryImageParser_TotalProcessedBuffers">TotalProcessedBuffers</a></td><td>
Gets the total number of buffer images processed so far.</td></tr></table>&nbsp;
<a href="#ibinaryimageparser-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_IBinaryImageParser_Start">Start</a></td><td>
Start the streaming data parser.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_IBinaryImageParser_Stop">Stop</a></td><td>
Stops the streaming data parser.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Parsing_IBinaryImageParser_Write">Write</a></td><td>
Writes a sequence of bytes onto the IBinaryImageParser stream for parsing.</td></tr></table>&nbsp;
<a href="#ibinaryimageparser-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_IBinaryImageParser_DataDiscarded">DataDiscarded</a></td><td>
Occurs when data image fails deserialization due to an exception.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_IBinaryImageParser_ParsingException">ParsingException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while attempting to parse data.</td></tr></table>&nbsp;
<a href="#ibinaryimageparser-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
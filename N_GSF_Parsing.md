# GSF.Parsing Namespace
 

Contains classes used to simplify, standardize and automate any kind of stream based parsing operation.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a></td><td>
Defines a base class that represents binary images for parsing or generation in terms of a header, body and footer.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a></td><td>
This class defines the fundamental functionality for parsing any stream of binary data.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Parsing_BooleanExpression">BooleanExpression</a></td><td>
Represents a boolean expression that can be parsed and executed at runtime.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Parsing_BooleanExpression_Variable">BooleanExpression.Variable</a></td><td>
Represents a variable that can be tweaked at runtime.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase(TTypeIdentifier)</a></td><td>
Represents the base class for a common binary image header implementation.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a></td><td>
This class defines a basic implementation of parsing functionality suitable for automating the parsing of a binary data stream represented as frames with common headers and returning the parsed data via an event.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Parsing_ISupportBinaryImageExtensions">ISupportBinaryImageExtensions</a></td><td>
Defines extension functions related to <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> implementations.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a></td><td>
This class defines a basic implementation of parsing functionality suitable for automating the parsing of multiple binary data streams, each represented as frames with common headers and returning the parsed data via an event.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3_SourceIdentifiableBuffer">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType).SourceIdentifiableBuffer</a></td><td>
Represents a source identifiable buffer.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Parsing_TemplatedExpressionParser">TemplatedExpressionParser</a></td><td>
Represents a template based token substitution parser that supports binary and advanced expressions.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Parsing_IBinaryImageParser">IBinaryImageParser</a></td><td>
This interface represents the protocol independent representation of a streaming data parser.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader(TTypeIdentifier)</a></td><td>
Defines the common header of a frame image for a set of parsed types, consisting at least of a type ID.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Parsing_IFrameImageParser_2">IFrameImageParser(TTypeIdentifier, TOutputType)</a></td><td>
This interface represents a basic implementation of parsing functionality suitable for automating the parsing of a binary data stream represented as frames with common headers and returning the parsed data via an event.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a></td><td>
Specifies that an object can support production or consumption of a binary image that represents the object.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage(TTypeIdentifier)</a></td><td>
Specifies that this <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> can produce or consume a frame of data represented as a binary image.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Parsing_ISupportSourceIdentifiableFrameImage_2">ISupportSourceIdentifiableFrameImage(TSourceIdentifier, TTypeIdentifier)</a></td><td>
Specifies that this <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> can produce or consume a frame of data represented as a binary image that can be identified by its data source.</td></tr></table>&nbsp;

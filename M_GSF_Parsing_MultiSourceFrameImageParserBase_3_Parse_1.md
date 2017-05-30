# MultiSourceFrameImageParserBase(*TSourceIdentifier*, *TTypeIdentifier*, *TOutputType*).Parse Method (*TSourceIdentifier*, ISupportBinaryImage)
 

Queues the object implementing the <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> interface, from the specified data source, onto the stream for parsing.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Parse(
	TSourceIdentifier source,
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> image
)
```

**VB**<br />
``` VB
Public Overridable Sub Parse ( 
	source As TSourceIdentifier,
	image As <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
)
```

**C++**<br />
``` C++
public:
virtual void Parse(
	TSourceIdentifier source, 
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>^ image
)
```

**F#**<br />
``` F#
abstract Parse : 
        source : 'TSourceIdentifier * 
        image : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> -> unit 
override Parse : 
        source : 'TSourceIdentifier * 
        image : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Parse(source, image);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">*TSourceIdentifier*</a><br />Identifier of the data source.</dd><dt>image</dt><dd>Type: <a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a><br />Object to be parsed that implements the <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> interface.</dd></dl>

## Remarks
This method takes the binary image from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> and writes the buffer to the <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a> stream for parsing.

## See Also


#### Reference
<a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType) Class</a><br /><a href="Overload_GSF_Parsing_MultiSourceFrameImageParserBase_3_Parse">Parse Overload</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
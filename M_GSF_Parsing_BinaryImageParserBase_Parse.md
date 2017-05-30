# BinaryImageParserBase.Parse Method 
 

Parses the object implementing the <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> interface.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Parse(
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> image
)
```

**VB**<br />
``` VB
Public Overridable Sub Parse ( 
	image As <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
)
```

**C++**<br />
``` C++
public:
virtual void Parse(
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>^ image
)
```

**F#**<br />
``` F#
abstract Parse : 
        image : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> -> unit 
override Parse : 
        image : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Parse(image);
```


#### Parameters
&nbsp;<dl><dt>image</dt><dd>Type: <a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a><br />Object to be parsed that implements the <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> interface.</dd></dl>

## Remarks
This function takes the binary image from <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> and writes the buffer to the <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a> stream for parsing.

## See Also


#### Reference
<a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
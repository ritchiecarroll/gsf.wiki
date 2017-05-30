# FrameImageParserBase(*TTypeIdentifier*, *TOutputType*).OnDataParsed Method 
 

Raises the <a href="E_GSF_Parsing_FrameImageParserBase_2_DataParsed">DataParsed</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnDataParsed(
	TOutputType output
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnDataParsed ( 
	output As TOutputType
)
```

**C++**<br />
``` C++
protected:
virtual void OnDataParsed(
	TOutputType output
)
```

**F#**<br />
``` F#
abstract OnDataParsed : 
        output : 'TOutputType -> unit 
override OnDataParsed : 
        output : 'TOutputType -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnDataParsed(output);
```


#### Parameters
&nbsp;<dl><dt>output</dt><dd>Type: <a href="T_GSF_Parsing_FrameImageParserBase_2">*TOutputType*</a><br />The object that was deserialized from binary image.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType) Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
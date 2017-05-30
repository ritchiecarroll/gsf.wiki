# FrameImageParserBase(*TTypeIdentifier*, *TOutputType*).OnOutputTypeNotFound Method 
 

Raises the <a href="E_GSF_Parsing_FrameImageParserBase_2_OutputTypeNotFound">OutputTypeNotFound</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnOutputTypeNotFound(
	TTypeIdentifier id
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnOutputTypeNotFound ( 
	id As TTypeIdentifier
)
```

**C++**<br />
``` C++
protected:
virtual void OnOutputTypeNotFound(
	TTypeIdentifier id
)
```

**F#**<br />
``` F#
abstract OnOutputTypeNotFound : 
        id : 'TTypeIdentifier -> unit 
override OnOutputTypeNotFound : 
        id : 'TTypeIdentifier -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnOutputTypeNotFound(id);
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="T_GSF_Parsing_FrameImageParserBase_2">*TTypeIdentifier*</a><br />The ID of the output type that was not found.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType) Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
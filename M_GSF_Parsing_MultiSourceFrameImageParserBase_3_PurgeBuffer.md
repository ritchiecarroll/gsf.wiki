# MultiSourceFrameImageParserBase(*TSourceIdentifier*, *TTypeIdentifier*, *TOutputType*).PurgeBuffer Method 
 

Clears the internal buffer of unparsed data received from the specified *source*.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void PurgeBuffer(
	TSourceIdentifier source
)
```

**VB**<br />
``` VB
Public Overridable Sub PurgeBuffer ( 
	source As TSourceIdentifier
)
```

**C++**<br />
``` C++
public:
virtual void PurgeBuffer(
	TSourceIdentifier source
)
```

**F#**<br />
``` F#
abstract PurgeBuffer : 
        source : 'TSourceIdentifier -> unit 
override PurgeBuffer : 
        source : 'TSourceIdentifier -> unit 
```

**JavaScript**<br />
``` JavaScript
function PurgeBuffer(source);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">*TSourceIdentifier*</a><br />Identifier of the data source.</dd></dl>

## Remarks
This method can be used to ensure that partial data received from the *source* is not kept in memory indefinitely.

## See Also


#### Reference
<a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType) Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
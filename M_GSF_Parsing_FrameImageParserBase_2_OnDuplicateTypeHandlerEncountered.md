# FrameImageParserBase(*TTypeIdentifier*, *TOutputType*).OnDuplicateTypeHandlerEncountered Method 
 

Raises the <a href="E_GSF_Parsing_FrameImageParserBase_2_DuplicateTypeHandlerEncountered">DuplicateTypeHandlerEncountered</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnDuplicateTypeHandlerEncountered(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> duplicateType,
	TTypeIdentifier id
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnDuplicateTypeHandlerEncountered ( 
	duplicateType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	id As TTypeIdentifier
)
```

**C++**<br />
``` C++
protected:
virtual void OnDuplicateTypeHandlerEncountered(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ duplicateType, 
	TTypeIdentifier id
)
```

**F#**<br />
``` F#
abstract OnDuplicateTypeHandlerEncountered : 
        duplicateType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        id : 'TTypeIdentifier -> unit 
override OnDuplicateTypeHandlerEncountered : 
        duplicateType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        id : 'TTypeIdentifier -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnDuplicateTypeHandlerEncountered(duplicateType, id);
```


#### Parameters
&nbsp;<dl><dt>duplicateType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> that defines a type ID that has already been defined.</dd><dt>id</dt><dd>Type: <a href="T_GSF_Parsing_FrameImageParserBase_2">*TTypeIdentifier*</a><br />The ID of the output type that was defined more than once.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType) Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
# FrameImageParserBase(*TTypeIdentifier*, *TOutputType*).DuplicateTypeHandlerEncountered Event
 

Occurs when more than one type has been defined that can deserialize the specified output type.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>, TTypeIdentifier>> DuplicateTypeHandlerEncountered
```

**VB**<br />
``` VB
Public Event DuplicateTypeHandlerEncountered As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>, TTypeIdentifier))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^, TTypeIdentifier>^>^ DuplicateTypeHandlerEncountered {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^, TTypeIdentifier>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^, TTypeIdentifier>^>^ value);
}
```

**F#**<br />
``` F#
member DuplicateTypeHandlerEncountered : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>, 'TTypeIdentifier>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>, 'TTypeIdentifier>>

```

**JavaScript**<br />
``` JavaScript
function add_DuplicateTypeHandlerEncountered(value);
function remove_DuplicateTypeHandlerEncountered(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>, <a href="T_GSF_Parsing_FrameImageParserBase_2">*TTypeIdentifier*</a>))

## Remarks
<a href="F_GSF_EventArgs_2_Argument1">Argument1</a> is the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> that defines a type ID that has already been defined.<br /><a href="F_GSF_EventArgs_2_Argument2">Argument2</a> is the ID of the output type that was defined more than once.

## See Also


#### Reference
<a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType) Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
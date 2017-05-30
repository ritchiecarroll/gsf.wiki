# FrameImageParserBase(*TTypeIdentifier*, *TOutputType*).OutputTypeNotFound Event
 

Occurs when matching an output type for deserializing the data image could not be found.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><TTypeIdentifier>> OutputTypeNotFound
```

**VB**<br />
``` VB
Public Event OutputTypeNotFound As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of TTypeIdentifier))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><TTypeIdentifier>^>^ OutputTypeNotFound {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><TTypeIdentifier>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><TTypeIdentifier>^>^ value);
}
```

**F#**<br />
``` F#
abstract OutputTypeNotFound : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><'TTypeIdentifier>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><'TTypeIdentifier>>
override OutputTypeNotFound : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><'TTypeIdentifier>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><'TTypeIdentifier>>
```

**JavaScript**<br />
``` JavaScript
function add_OutputTypeNotFound(value);
function remove_OutputTypeNotFound(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Parsing_FrameImageParserBase_2">*TTypeIdentifier*</a>))

#### Implements
<a href="E_GSF_Parsing_IFrameImageParser_2_OutputTypeNotFound">IFrameImageParser(TTypeIdentifier, TOutputType).OutputTypeNotFound</a><br />

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the ID of the output type that could not be found.

## See Also


#### Reference
<a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType) Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
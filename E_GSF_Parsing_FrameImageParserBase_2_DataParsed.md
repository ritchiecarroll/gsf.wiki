# FrameImageParserBase(*TTypeIdentifier*, *TOutputType*).DataParsed Event
 

Occurs when a data image is deserialized successfully to one of the output types that the data image represents.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><TOutputType>> DataParsed
```

**VB**<br />
``` VB
Public Event DataParsed As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of TOutputType))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><TOutputType>^>^ DataParsed {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><TOutputType>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><TOutputType>^>^ value);
}
```

**F#**<br />
``` F#
abstract DataParsed : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><'TOutputType>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><'TOutputType>>
override DataParsed : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><'TOutputType>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><'TOutputType>>
```

**JavaScript**<br />
``` JavaScript
function add_DataParsed(value);
function remove_DataParsed(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Parsing_FrameImageParserBase_2">*TOutputType*</a>))

#### Implements
<a href="E_GSF_Parsing_IFrameImageParser_2_DataParsed">IFrameImageParser(TTypeIdentifier, TOutputType).DataParsed</a><br />

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the object that was deserialized from the binary image.

## See Also


#### Reference
<a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType) Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
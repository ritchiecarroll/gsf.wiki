# MultiSourceFrameImageParserBase(*TSourceIdentifier*, *TTypeIdentifier*, *TOutputType*).SourceDataParsed Event
 

Occurs when a data image is deserialized successfully to one or more of the output types that the data image represents.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><TSourceIdentifier, <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><TOutputType>>> SourceDataParsed
```

**VB**<br />
``` VB
Public Event SourceDataParsed As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of TSourceIdentifier, <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of TOutputType)))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><TSourceIdentifier, <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><TOutputType>^>^>^ SourceDataParsed {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><TSourceIdentifier, <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><TOutputType>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><TSourceIdentifier, <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><TOutputType>^>^>^ value);
}
```

**F#**<br />
``` F#
member SourceDataParsed : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><'TSourceIdentifier, <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><'TOutputType>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><'TSourceIdentifier, <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><'TOutputType>>>

```

**JavaScript**<br />
``` JavaScript
function add_SourceDataParsed(value);
function remove_SourceDataParsed(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">*TSourceIdentifier*</a>, <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">*TOutputType*</a>)))

## Remarks
<a href="F_GSF_EventArgs_2_Argument1">Argument1</a> is the ID of the source for the data image.<br /><a href="F_GSF_EventArgs_2_Argument2">Argument2</a> is a list of objects deserialized from the data image.

## See Also


#### Reference
<a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType) Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
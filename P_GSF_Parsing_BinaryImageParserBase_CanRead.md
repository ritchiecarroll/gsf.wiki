# BinaryImageParserBase.CanRead Property 
 

Gets a value indicating whether the current stream supports reading.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CanRead { get; }
```

**VB**<br />
``` VB
Public Overrides ReadOnly Property CanRead As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> CanRead {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () override;
}
```

**F#**<br />
``` F#
abstract CanRead : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
override CanRead : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_CanRead();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
The <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a> is implemented as a WriteOnly stream, so this defaults to false.

## See Also


#### Reference
<a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
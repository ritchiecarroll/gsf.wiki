# TemplatedExpressionParser.ReservedSymbols Property 
 

Gets the reserved symbols - this includes all delimiters and expression operators.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a>[] ReservedSymbols { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ReservedSymbols As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>()
	Get
```

**C++**<br />
``` C++
public:
property array<<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a>>^ ReservedSymbols {
	array<<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a>>^ get ();
}
```

**F#**<br />
``` F#
member ReservedSymbols : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a>[] with get

```

**JavaScript**<br />
``` JavaScript
function get_ReservedSymbols();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>[]

## Remarks
The default reserved symbol list is: \, <, >, =, !, {, }, [ and ]

## See Also


#### Reference
<a href="T_GSF_Parsing_TemplatedExpressionParser">TemplatedExpressionParser Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
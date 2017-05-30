# TemplatedExpressionParser Constructor (Char, Char, Char, Char)
 

Creates a new <a href="T_GSF_Parsing_TemplatedExpressionParser">TemplatedExpressionParser</a> with desired delimiters.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TemplatedExpressionParser(
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> startTokenDelimiter,
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> endTokenDelimiter,
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> startExpressionDelimiter,
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> endExpressionDelimiter
)
```

**VB**<br />
``` VB
Public Sub New ( 
	startTokenDelimiter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>,
	endTokenDelimiter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>,
	startExpressionDelimiter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>,
	endExpressionDelimiter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>
)
```

**C++**<br />
``` C++
public:
TemplatedExpressionParser(
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> startTokenDelimiter, 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> endTokenDelimiter, 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> startExpressionDelimiter, 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> endExpressionDelimiter
)
```

**F#**<br />
``` F#
new : 
        startTokenDelimiter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> * 
        endTokenDelimiter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> * 
        startExpressionDelimiter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> * 
        endExpressionDelimiter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> -> TemplatedExpressionParser
```

**JavaScript**<br />
``` JavaScript
GSF.Parsing.TemplatedExpressionParser = function(startTokenDelimiter, endTokenDelimiter, startExpressionDelimiter, endExpressionDelimiter);
```


#### Parameters
&nbsp;<dl><dt>startTokenDelimiter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Character that identifies the beginning of a token.</dd><dt>endTokenDelimiter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Character that identifies the end of a token.</dd><dt>startExpressionDelimiter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Character that identifies the beginning of an expression.</dd><dt>endExpressionDelimiter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Character that identifies the beginning of an expression.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Parsing_TemplatedExpressionParser">TemplatedExpressionParser Class</a><br /><a href="Overload_GSF_Parsing_TemplatedExpressionParser__ctor">TemplatedExpressionParser Overload</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
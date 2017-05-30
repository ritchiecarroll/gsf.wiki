# StringExtensions.JoinKeyValuePairs Method 
 

Combines a dictionary of key-value pairs in to a string.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> JoinKeyValuePairs(
	this <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> pairs,
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> parameterDelimiter = ';',
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> keyValueDelimiter = '=',
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> startValueDelimiter = '{',
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> endValueDelimiter = '}'
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function JoinKeyValuePairs ( 
	pairs As <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>),
	Optional parameterDelimiter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a> = ";"C,
	Optional keyValueDelimiter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a> = "="C,
	Optional startValueDelimiter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a> = "{"C,
	Optional endValueDelimiter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a> = "}"C
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ JoinKeyValuePairs(
	<a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ pairs, 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> parameterDelimiter = L';', 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> keyValueDelimiter = L'=', 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> startValueDelimiter = L'{', 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> endValueDelimiter = L'}'
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member JoinKeyValuePairs : 
        pairs : <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> * 
        ?parameterDelimiter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> * 
        ?keyValueDelimiter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> * 
        ?startValueDelimiter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> * 
        ?endValueDelimiter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> 
(* Defaults:
        let _parameterDelimiter = defaultArg parameterDelimiter ';'
        let _keyValueDelimiter = defaultArg keyValueDelimiter '='
        let _startValueDelimiter = defaultArg startValueDelimiter '{'
        let _endValueDelimiter = defaultArg endValueDelimiter '}'
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.StringExtensions.JoinKeyValuePairs = function(pairs, parameterDelimiter, keyValueDelimiter, startValueDelimiter, endValueDelimiter);
```


#### Parameters
&nbsp;<dl><dt>pairs</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">System.Collections.Generic.IDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Dictionary of key-value pairs.</dd><dt>parameterDelimiter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Character that delimits one key-value pair from another (e.g. ';').</dd><dt>keyValueDelimiter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Character that delimits a key from its value (e.g. '=').</dd><dt>startValueDelimiter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Optional character that marks the start of a value such that value could contain other *parameterDelimiter* or *keyValueDelimiter* characters (e.g., "{").</dd><dt>endValueDelimiter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Optional character that marks the end of a value such that value could contain other *parameterDelimiter* or *keyValueDelimiter* characters (e.g., "}").</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string of key-value pairs.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
Values will be escaped within *startValueDelimiter* and *endValueDelimiter* to contain nested key/value pair expressions like the following: `normalKVP=-1; nestedKVP={p1=true; p2=0.001}`, when either the *parameterDelimiter* or *keyValueDelimiter* are detected in the value of the key/value pair.

## See Also


#### Reference
<a href="T_GSF_StringExtensions">StringExtensions Class</a><br /><a href="N_GSF">GSF Namespace</a><br />
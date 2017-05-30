# StringExtensions.ParseKeyValuePairs Method 
 

Parses key/value pair expressions from a string. Parameter pairs are delimited by *keyValueDelimiter* and multiple pairs separated by *parameterDelimiter*. Supports encapsulated nested expressions.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> ParseKeyValuePairs(
	this <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> parameterDelimiter = ';',
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> keyValueDelimiter = '=',
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> startValueDelimiter = '{',
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> endValueDelimiter = '}',
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ignoreDuplicateKeys = true
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function ParseKeyValuePairs ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional parameterDelimiter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a> = ";"C,
	Optional keyValueDelimiter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a> = "="C,
	Optional startValueDelimiter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a> = "{"C,
	Optional endValueDelimiter As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a> = "}"C,
	Optional ignoreDuplicateKeys As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ ParseKeyValuePairs(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value, 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> parameterDelimiter = L';', 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> keyValueDelimiter = L'=', 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> startValueDelimiter = L'{', 
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> endValueDelimiter = L'}', 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ignoreDuplicateKeys = true
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member ParseKeyValuePairs : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?parameterDelimiter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> * 
        ?keyValueDelimiter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> * 
        ?startValueDelimiter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> * 
        ?endValueDelimiter : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> * 
        ?ignoreDuplicateKeys : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _parameterDelimiter = defaultArg parameterDelimiter ';'
        let _keyValueDelimiter = defaultArg keyValueDelimiter '='
        let _startValueDelimiter = defaultArg startValueDelimiter '{'
        let _endValueDelimiter = defaultArg endValueDelimiter '}'
        let _ignoreDuplicateKeys = defaultArg ignoreDuplicateKeys true
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> 

```

**JavaScript**<br />
``` JavaScript
GSF.StringExtensions.ParseKeyValuePairs = function(value, parameterDelimiter, keyValueDelimiter, startValueDelimiter, endValueDelimiter, ignoreDuplicateKeys);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String containing key/value pair expressions to parse.</dd><dt>parameterDelimiter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Character that delimits one key/value pair from another.</dd><dt>keyValueDelimiter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Character that delimits key from value.</dd><dt>startValueDelimiter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Optional character that marks the start of a value such that value could contain other *parameterDelimiter* or *keyValueDelimiter* characters.</dd><dt>endValueDelimiter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Optional character that marks the end of a value such that value could contain other *parameterDelimiter* or *keyValueDelimiter* characters.</dd><dt>ignoreDuplicateKeys (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag determines whether duplicates are ignored. If flag is set to `false` an <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a> will be thrown when all key parameters are not unique.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Dictionary of key/value pairs.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>value is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>All delimiters must be unique -or- all keys must be unique when *ignoreDuplicateKeys* is set to `false`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a></td><td>Total nested key/value pair expressions are mismatched -or- encountered *endValueDelimiter* before *startValueDelimiter*.</td></tr></table>

## Remarks

Parses a string containing key/value pair expressions (e.g., "localPort=5001; transportProtocol=UDP; interface=0.0.0.0"). This method treats all "keys" as case-insensitive. Nesting of key/value pair expressions is allowed by encapsulating the value using the *startValueDelimiter* and *endValueDelimiter* values (e.g., "dataChannel={Port=-1;Clients=localhost:8800}; commandChannel={Port=8900}; dataFormat=FloatingPoint;"). There must be one *endValueDelimiter* for each encountered *startValueDelimiter* in the value or a <a href="http://msdn2.microsoft.com/en-us/library/b5s9cs7s" target="_blank">FormatException</a> will be thrown. Multiple levels of nesting is supported. If the *ignoreDuplicateKeys* flag is set to `false` an <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a> will be thrown when all key parameters are not unique. Note that keys within nested expressions are considered separate key/value pair strings and are not considered when checking for duplicate keys.


## See Also


#### Reference
<a href="T_GSF_StringExtensions">StringExtensions Class</a><br /><a href="N_GSF">GSF Namespace</a><br />
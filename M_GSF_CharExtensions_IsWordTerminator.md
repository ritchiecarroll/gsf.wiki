# CharExtensions.IsWordTerminator Method 
 

Tests a character to determine if it marks the end of a typical English word.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsWordTerminator(
	this <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> value
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function IsWordTerminator ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsWordTerminator(
	<a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">wchar_t</a> value
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member IsWordTerminator : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">char</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.CharExtensions.IsWordTerminator = function(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Input character to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if character is a work separator.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">Char</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
Performs no testing for ASCII codes > 127.<br /> Does not separate words based on punctuation of ' % - _ <br /> However does include the angle bracket symbols < > as separators<br /><br /> For reference the standard char tests are: <ul><li>"IsSperator (1) == simple space (32 or 160) only.</li><li>IsPunctuation (23) == . , ! ? : ; " ' [ ] { } ( ) \ / @ % # * & - _ (plus other char's > 127)</li><li>IsSymbol (8) == $ + < > = ^ ` ~</li><li>IsWhiteSpace (6) == control char's 9 thru 13, plus 32 -- TAB, LF, VT, FF, CR, SP</li></ul>

## See Also


#### Reference
<a href="T_GSF_CharExtensions">CharExtensions Class</a><br /><a href="N_GSF">GSF Namespace</a><br />
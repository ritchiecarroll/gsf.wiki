# ValueExpressionParser.HasThisKeywords Method 
 

Returns a flag that determines if the "this" keyword exists with the specified *expression*.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> HasThisKeywords(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> expression
)
```

**VB**<br />
``` VB
Public Shared Function HasThisKeywords ( 
	expression As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> HasThisKeywords(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ expression
)
```

**F#**<br />
``` F#
static member HasThisKeywords : 
        expression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.ComponentModel.ValueExpressionParser.HasThisKeywords = function(expression);
```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Expression to search.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if "this" keyword exists in expression; otherwise, `false`.

## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionParser">ValueExpressionParser Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />
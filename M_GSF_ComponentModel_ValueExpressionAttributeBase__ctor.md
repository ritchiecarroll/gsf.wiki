# ValueExpressionAttributeBase Constructor 
 

Creates a new <a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase</a>

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected ValueExpressionAttributeBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> expression
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	expression As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
ValueExpressionAttributeBase(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ expression
)
```

**F#**<br />
``` F#
new : 
        expression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> ValueExpressionAttributeBase
```

**JavaScript**<br />
``` JavaScript
GSF.ComponentModel.ValueExpressionAttributeBase = function(expression);
```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />C# expression that will evaluate to the desired value.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Parameter *expression* cannot be `null`.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />
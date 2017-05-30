# ValidationService.AddValidation Method 
 

Adds a new validation.

**Namespace:**&nbsp;<a href="N_GSF_Validation">GSF.Validation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddValidation(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> source,
	<a href="T_GSF_Validation_IValidator">IValidator</a> validator
)
```

**VB**<br />
``` VB
Public Sub AddValidation ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	validator As <a href="T_GSF_Validation_IValidator">IValidator</a>
)
```

**C++**<br />
``` C++
public:
void AddValidation(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ source, 
	<a href="T_GSF_Validation_IValidator">IValidator</a>^ validator
)
```

**F#**<br />
``` F#
member AddValidation : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        validator : <a href="T_GSF_Validation_IValidator">IValidator</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function AddValidation(source, validator);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The source that will provide the value to be validated.</dd><dt>validator</dt><dd>Type: <a href="T_GSF_Validation_IValidator">GSF.Validation.IValidator</a><br />The <a href="T_GSF_Validation_IValidator">IValidator</a> that will validate the value.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*source* or *validator* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Validation_ValidationService">ValidationService Class</a><br /><a href="N_GSF_Validation">GSF.Validation Namespace</a><br />
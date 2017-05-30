# ValidationService.Validate Method 
 

Executes all validations.

**Namespace:**&nbsp;<a href="N_GSF_Validation">GSF.Validation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Validate(
	out <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> validationErrors
)
```

**VB**<br />
``` VB
Public Function Validate ( 
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef validationErrors As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Validate(
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^% validationErrors
)
```

**F#**<br />
``` F#
member Validate : 
        validationErrors : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function Validate(validationErrors);
```


#### Parameters
&nbsp;<dl><dt>validationErrors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Errors messages returned by one or more of the validations.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br /><strong>true</strong> if the validation completes without errors; otherwise <strong>false</strong>.

## See Also


#### Reference
<a href="T_GSF_Validation_ValidationService">ValidationService Class</a><br /><a href="N_GSF_Validation">GSF.Validation Namespace</a><br />
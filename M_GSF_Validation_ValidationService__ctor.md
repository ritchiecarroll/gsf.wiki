# ValidationService Constructor 
 

Initializes a new instance of the <a href="T_GSF_Validation_ValidationService">ValidationService</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Validation">GSF.Validation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ValidationService(
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> valueLookupHandler
)
```

**VB**<br />
``` VB
Public Sub New ( 
	valueLookupHandler As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)
)
```

**C++**<br />
``` C++
public:
ValidationService(
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ valueLookupHandler
)
```

**F#**<br />
``` F#
new : 
        valueLookupHandler : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> -> ValidationService
```

**JavaScript**<br />
``` JavaScript
GSF.Validation.ValidationService = function(valueLookupHandler);
```


#### Parameters
&nbsp;<dl><dt>valueLookupHandler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br /><a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that will lookup the value to be validated.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Validation_ValidationService">ValidationService Class</a><br /><a href="N_GSF_Validation">GSF.Validation Namespace</a><br />
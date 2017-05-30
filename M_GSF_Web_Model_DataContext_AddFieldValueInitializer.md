# DataContext.AddFieldValueInitializer Method (String, String)
 

Adds a new field value initializer.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddFieldValueInitializer(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fieldName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> initialValueScript = null
)
```

**VB**<br />
``` VB
Public Sub AddFieldValueInitializer ( 
	fieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional initialValueScript As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing
)
```

**C++**<br />
``` C++
public:
void AddFieldValueInitializer(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fieldName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ initialValueScript = nullptr
)
```

**F#**<br />
``` F#
member AddFieldValueInitializer : 
        fieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?initialValueScript : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _initialValueScript = defaultArg initialValueScript null
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function AddFieldValueInitializer(fieldName, initialValueScript);
```


#### Parameters
&nbsp;<dl><dt>fieldName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field name (as defined in model).</dd><dt>initialValueScript (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Javascript based initial value for field.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_AddFieldValueInitializer">AddFieldValueInitializer Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />
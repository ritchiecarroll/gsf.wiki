# DataContext.GetPrimaryLabelField Method (Type)
 

Gets the field name targeted as the primary label for the modeled table.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetPrimaryLabelField(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> model
)
```

**VB**<br />
``` VB
Public Function GetPrimaryLabelField ( 
	model As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetPrimaryLabelField(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ model
)
```

**F#**<br />
``` F#
member GetPrimaryLabelField : 
        model : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function GetPrimaryLabelField(model);
```


#### Parameters
&nbsp;<dl><dt>model</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Modeled database table (or view) type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Field name targeted as the primary label for the modeled table.

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_GetPrimaryLabelField">GetPrimaryLabelField Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />
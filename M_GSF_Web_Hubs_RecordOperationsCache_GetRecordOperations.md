# RecordOperationsCache.GetRecordOperations Method (Type)
 

Gets record operation methods for specified modeled table type.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>[] GetRecordOperations(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> model
)
```

**VB**<br />
``` VB
Public Function GetRecordOperations ( 
	model As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)()
```

**C++**<br />
``` C++
public:
array<<a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^>^ GetRecordOperations(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ model
)
```

**F#**<br />
``` F#
member GetRecordOperations : 
        model : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>[] 

```

**JavaScript**<br />
``` JavaScript
function GetRecordOperations(model);
```


#### Parameters
&nbsp;<dl><dt>model</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Model type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)[]<br />record operation methods for specified modeled table type.

## See Also


#### Reference
<a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache Class</a><br /><a href="Overload_GSF_Web_Hubs_RecordOperationsCache_GetRecordOperations">GetRecordOperations Overload</a><br /><a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />
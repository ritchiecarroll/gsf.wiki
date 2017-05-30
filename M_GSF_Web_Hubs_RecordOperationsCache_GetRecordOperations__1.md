# RecordOperationsCache.GetRecordOperations(*TModel*) Method 
 

Gets record operation methods for specified modeled table.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>[] GetRecordOperations<TModel>()
where TModel : class, new()

```

**VB**<br />
``` VB
Public Function GetRecordOperations(Of TModel As {Class, New}) As <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)()
```

**C++**<br />
``` C++
public:
generic<typename TModel>
where TModel : ref class, gcnew()
array<<a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^>^ GetRecordOperations()
```

**F#**<br />
``` F#
member GetRecordOperations : unit -> <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>[]  when 'TModel : not struct, new()

```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TModel</dt><dd>Modeled table.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)[]<br />record operation methods for specified modeled table.

## See Also


#### Reference
<a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache Class</a><br /><a href="Overload_GSF_Web_Hubs_RecordOperationsCache_GetRecordOperations">GetRecordOperations Overload</a><br /><a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />
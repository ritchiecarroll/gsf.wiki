# TableOperations(*T*) Constructor (AdoDataConnection, Action(Exception), IEnumerable(KeyValuePair(String, String)))
 

Creates a new <a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T)</a> using provided *exceptionHandler*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TableOperations(
	<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> connection,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionHandler,
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>> customTokens = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	connection As <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a>,
	exceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>),
	Optional customTokens As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)) = Nothing
)
```

**C++**<br />
``` C++
public:
TableOperations(
	<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a>^ connection, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionHandler, 
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>>^ customTokens = nullptr
)
```

**F#**<br />
``` F#
new : 
        connection : <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> * 
        exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> * 
        ?customTokens : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>> 
(* Defaults:
        let _customTokens = defaultArg customTokens null
*)
-> TableOperations
```

**JavaScript**<br />
``` JavaScript
GSF.Data.Model.TableOperations = function(connection, exceptionHandler, customTokens);
```


#### Parameters
&nbsp;<dl><dt>connection</dt><dd>Type: <a href="T_GSF_Data_AdoDataConnection">GSF.Data.AdoDataConnection</a><br /><a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> instance to use for database operations.</dd><dt>exceptionHandler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Delegate to handle table operation exceptions.</dd><dt>customTokens (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>))<br />Custom run-time tokens to apply to any modeled <a href="T_GSF_Data_Model_AmendExpressionAttribute">AmendExpressionAttribute</a> values.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*connection* cannot be `null`.</td></tr></table>

## Remarks

When exception handler is provided, table operations will not throw exceptions for database calls, any encountered exceptions will be passed to handler for processing.

The *customTokens* can be used to apply run-time tokens to any defined <a href="T_GSF_Data_Model_AmendExpressionAttribute">AmendExpressionAttribute</a> values, for example, given the following amendment expression applied to a modeled class: 
```
[AmendExpression("TOP {count}", 
    TargetExpression = TargetExpression.FieldList,
    AffixPosition = AffixPosition.Prefix,
    StatementTypes = StatementTypes.SelectSet)]]
```
 The *customTokens* key/value pairs could be set as follows at run-time: 
```
int count = 200;
customTokens = new[] { new KeyValuePair<string, string>("{count}", $"{count}") };
```



## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1__ctor">TableOperations(T) Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />
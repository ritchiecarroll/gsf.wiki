# TableOperations(*T*).NewRecordFunction Method 
 

Gets a delegate for the <a href="M_GSF_Data_Model_TableOperations_1_NewRecord">NewRecord()</a> function for specified type *T*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T> NewRecordFunction()
```

**VB**<br />
``` VB
Public Shared Function NewRecordFunction As <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(Of T)
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T>^ NewRecordFunction()
```

**F#**<br />
``` F#
static member NewRecordFunction : unit -> <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><'T> 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.Model.TableOperations.NewRecordFunction = function();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(<a href="T_GSF_Data_Model_TableOperations_1">*T*</a>)<br />Delegate for the <a href="M_GSF_Data_Model_TableOperations_1_NewRecord">NewRecord()</a> function.

## Remarks
This method is useful to create a new type *T* instance when no data connection is available, applying any modeled default values as specified by a <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> or <a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a> on the model properties.

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />
# TableOperations(*T*).ApplyRecordUpdatesFunction Method 
 

Gets a delegate for the <a href="M_GSF_Data_Model_TableOperations_1_ApplyRecordUpdates">ApplyRecordUpdates(T)</a> method for specified type *T*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T> ApplyRecordUpdatesFunction()
```

**VB**<br />
``` VB
Public Shared Function ApplyRecordUpdatesFunction As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of T)
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T>^ ApplyRecordUpdatesFunction()
```

**F#**<br />
``` F#
static member ApplyRecordUpdatesFunction : unit -> <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><'T> 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.Model.TableOperations.ApplyRecordUpdatesFunction = function();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="T_GSF_Data_Model_TableOperations_1">*T*</a>)<br />Delegate for the <a href="M_GSF_Data_Model_TableOperations_1_ApplyRecordUpdates">ApplyRecordUpdates(T)</a> method.

## Remarks
This method is useful to apply update values to an existing type *T* instance when no data connection is available, applying any modeled update values as specified by instances of the <a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a> on the model properties.

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />
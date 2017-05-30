# TableOperations(*T*).LoadRecordFunction Method 
 

Gets a delegate for the <a href="M_GSF_Data_Model_TableOperations_1_LoadRecord">LoadRecord(DataRow)</a> function for specified type *T*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>, T> LoadRecordFunction()
```

**VB**<br />
``` VB
Public Shared Function LoadRecordFunction As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>, T)
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>^, T>^ LoadRecordFunction()
```

**F#**<br />
``` F#
static member LoadRecordFunction : unit -> <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>, 'T> 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.Model.TableOperations.LoadRecordFunction = function();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>, <a href="T_GSF_Data_Model_TableOperations_1">*T*</a>)<br />Delegate for the <a href="M_GSF_Data_Model_TableOperations_1_LoadRecord">LoadRecord(DataRow)</a> function.

## Remarks
This method is useful to deserialize a <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> into a type *T* instance when no data connection is available, e.g., when using a deserialized <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>.

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />
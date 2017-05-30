# Int24.GetTypeCode Method 
 

Returns the System.TypeCode for value type System.Int32 (there is no defined type code for an Int24).

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a> GetTypeCode()
```

**VB**<br />
``` VB
Public Function GetTypeCode As <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a> GetTypeCode() sealed
```

**F#**<br />
``` F#
abstract GetTypeCode : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a> 
override GetTypeCode : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a> 
```

**JavaScript**<br />
``` JavaScript
function GetTypeCode();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a><br />The enumerated constant, System.TypeCode.Int32.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/16h3y92c" target="_blank">IConvertible.GetTypeCode()</a><br />

## Remarks
There is no defined Int24 type code and since an Int24 will easily fit inside an Int32, the Int32 type code is returned.

## See Also


#### Reference
<a href="T_GSF_Int24">Int24 Structure</a><br /><a href="N_GSF">GSF Namespace</a><br />
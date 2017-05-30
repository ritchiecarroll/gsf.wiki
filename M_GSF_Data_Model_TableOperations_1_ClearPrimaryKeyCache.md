# TableOperations(*T*).ClearPrimaryKeyCache Method 
 

Clears the primary key cache for this <a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T)</a> instance.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ClearPrimaryKeyCache()
```

**VB**<br />
``` VB
Public Sub ClearPrimaryKeyCache
```

**C++**<br />
``` C++
public:
virtual void ClearPrimaryKeyCache() sealed
```

**F#**<br />
``` F#
abstract ClearPrimaryKeyCache : unit -> unit 
override ClearPrimaryKeyCache : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function ClearPrimaryKeyCache();
```


#### Implements
<a href="M_GSF_Data_Model_ITableOperations_ClearPrimaryKeyCache">ITableOperations.ClearPrimaryKeyCache()</a><br />

## Remarks

This method is intended to be used in conjunction with calls to the overloads for <a href="M_GSF_Data_Model_TableOperations_1_QueryRecords_2">QueryRecords(String, Boolean, Int32, Int32, RecordRestriction)</a> which are used for record pagination.

If record set is known to have changed outside purview of this class, this method should be called so that primary key cache can be reloaded.


## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />
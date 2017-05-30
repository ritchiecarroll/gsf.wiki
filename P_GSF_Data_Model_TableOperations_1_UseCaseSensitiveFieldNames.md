# TableOperations(*T*).UseCaseSensitiveFieldNames Property 
 

Gets or sets flag that determines if field names should be treated as case sensitive. Defaults to `false`.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseCaseSensitiveFieldNames { get; set; }
```

**VB**<br />
``` VB
Public Property UseCaseSensitiveFieldNames As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseCaseSensitiveFieldNames {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract UseCaseSensitiveFieldNames : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
override UseCaseSensitiveFieldNames : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_UseCaseSensitiveFieldNames();
function set_UseCaseSensitiveFieldNames(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_Data_Model_ITableOperations_UseCaseSensitiveFieldNames">ITableOperations.UseCaseSensitiveFieldNames</a><br />

## Remarks
In cases where modeled table fields have applied <a href="T_GSF_Data_Model_UseEscapedNameAttribute">UseEscapedNameAttribute</a>, this flag will be used to properly update escaped field names that may be case sensitive.

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />
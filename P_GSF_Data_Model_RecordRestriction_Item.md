# RecordRestriction.Item Property 
 

Gets or sets <a href="F_GSF_Data_Model_RecordRestriction_Parameters">Parameters</a> field value for the specified *index*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> this[
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ default[<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index] {
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ get (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index);
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ value);
}
```

**F#**<br />
``` F#
member Item : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Item(index);
function set_Item(value);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index into <a href="F_GSF_Data_Model_RecordRestriction_Parameters">Parameters</a> field array.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br /><a href="F_GSF_Data_Model_RecordRestriction_Parameters">Parameters</a> field value for the specified *index*.

## See Also


#### Reference
<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />
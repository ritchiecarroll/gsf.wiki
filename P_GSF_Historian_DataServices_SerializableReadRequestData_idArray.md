# SerializableReadRequestData.idArray Property 
 

XML array of integer historian ID's.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/t67f0789" target="_blank">XmlArrayAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 0)]
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>[] idArray { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/t67f0789" target="_blank">XmlArrayAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order := 0)>
Public Property idArray As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>()
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/t67f0789" target="_blank">XmlArrayAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 0)]
property array<<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ idArray {
	array<<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ get ();
	void set (array<<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/t67f0789" target="_blank">XmlArrayAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 0)>]
member idArray : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>[] with get, set

```

**JavaScript**<br />
``` JavaScript
function get_idArray();
function set_idArray(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_SerializableReadRequestData">SerializableReadRequestData Class</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />
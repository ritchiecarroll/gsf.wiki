# Adapter.TypeName Property 
 

Gets or sets the text representation of the <a href="T_GSF_Adapters_Adapter">Adapter</a>'s TypeName.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
[<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)]
public virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> TypeName { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)>
Public Overridable Property TypeName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
[<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>::Hidden)]
virtual property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ TypeName {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)>]
abstract TypeName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)>]
override TypeName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_TypeName();
function set_TypeName(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

#### Implements
<a href="P_GSF_Adapters_IAdapter_TypeName">IAdapter.TypeName</a><br />

## Remarks
This can be used for looking up the TypeName of the <a href="T_GSF_Adapters_Adapter">Adapter</a> when deserializing it using <a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">XmlSerializer</a>.

## See Also


#### Reference
<a href="T_GSF_Adapters_Adapter">Adapter Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />
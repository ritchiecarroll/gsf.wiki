# ServerBase.TextEncoding Property 
 

Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> to be used for the text sent to the connected clients.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)]
public virtual <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> TextEncoding { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>
<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)>
Public Overridable Property TextEncoding As <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>::Hidden)]
virtual property <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a>^ TextEncoding {
	<a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)>]
abstract TextEncoding : <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> with get, set
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)>]
override TextEncoding : <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_TextEncoding();
function set_TextEncoding(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a>

#### Implements
<a href="P_GSF_Communication_IServer_TextEncoding">IServer.TextEncoding</a><br />

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />
# TlsClient.RemoteCertificateValidationCallback Property 
 

Gets or sets the callback used to verify remote certificates.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)]
public <a href="http://msdn2.microsoft.com/en-us/library/ms145054" target="_blank">RemoteCertificateValidationCallback</a> RemoteCertificateValidationCallback { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>
<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)>
Public Property RemoteCertificateValidationCallback As <a href="http://msdn2.microsoft.com/en-us/library/ms145054" target="_blank">RemoteCertificateValidationCallback</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>::Hidden)]
property <a href="http://msdn2.microsoft.com/en-us/library/ms145054" target="_blank">RemoteCertificateValidationCallback</a>^ RemoteCertificateValidationCallback {
	<a href="http://msdn2.microsoft.com/en-us/library/ms145054" target="_blank">RemoteCertificateValidationCallback</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/ms145054" target="_blank">RemoteCertificateValidationCallback</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)>]
member RemoteCertificateValidationCallback : <a href="http://msdn2.microsoft.com/en-us/library/ms145054" target="_blank">RemoteCertificateValidationCallback</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_RemoteCertificateValidationCallback();
function set_RemoteCertificateValidationCallback(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms145054" target="_blank">RemoteCertificateValidationCallback</a>

## Remarks
Setting this property overrides the validation callback in the <a href="P_GSF_Communication_TlsClient_CertificateChecker">CertificateChecker</a>.

## See Also


#### Reference
<a href="T_GSF_Communication_TlsClient">TlsClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />
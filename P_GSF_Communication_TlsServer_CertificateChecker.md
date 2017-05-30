# TlsServer.CertificateChecker Property 
 

Gets or sets the certificate checker used to validate remote certificates.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)]
public <a href="T_GSF_Net_Security_ICertificateChecker">ICertificateChecker</a> CertificateChecker { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>
<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)>
Public Property CertificateChecker As <a href="T_GSF_Net_Security_ICertificateChecker">ICertificateChecker</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>::Hidden)]
property <a href="T_GSF_Net_Security_ICertificateChecker">ICertificateChecker</a>^ CertificateChecker {
	<a href="T_GSF_Net_Security_ICertificateChecker">ICertificateChecker</a>^ get ();
	void set (<a href="T_GSF_Net_Security_ICertificateChecker">ICertificateChecker</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/zdx44zck" target="_blank">DesignerSerializationVisibilityAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/5fkcx684" target="_blank">DesignerSerializationVisibility</a>.Hidden)>]
member CertificateChecker : <a href="T_GSF_Net_Security_ICertificateChecker">ICertificateChecker</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_CertificateChecker();
function set_CertificateChecker(value);
```


#### Property Value
Type: <a href="T_GSF_Net_Security_ICertificateChecker">ICertificateChecker</a>

## Remarks
The certificate checker will only be used to validate certificates if the <a href="P_GSF_Communication_TlsServer_RemoteCertificateValidationCallback">RemoteCertificateValidationCallback</a> is set to null.

## See Also


#### Reference
<a href="T_GSF_Communication_TlsServer">TlsServer Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />
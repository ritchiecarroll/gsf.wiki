# CertificatePolicyChecker.GetTrustedCertificate Method 
 

Searches the list of trusted certificates for a certificate that matches the given remote certificate.

**Namespace:**&nbsp;<a href="N_GSF_Net_Security">GSF.Net.Security</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> GetTrustedCertificate(
	<a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> remoteCertificate
)
```

**VB**<br />
``` VB
Public Function GetTrustedCertificate ( 
	remoteCertificate As <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a>^ GetTrustedCertificate(
	<a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a>^ remoteCertificate
)
```

**F#**<br />
``` F#
member GetTrustedCertificate : 
        remoteCertificate : <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> 

```

**JavaScript**<br />
``` JavaScript
function GetTrustedCertificate(remoteCertificate);
```


#### Parameters
&nbsp;<dl><dt>remoteCertificate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">System.Security.Cryptography.X509Certificates.X509Certificate</a><br />Remote certificate to search for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a><br />Trusted X509 certificate, if found; otherwise, `null`.

## See Also


#### Reference
<a href="T_GSF_Net_Security_CertificatePolicyChecker">CertificatePolicyChecker Class</a><br /><a href="N_GSF_Net_Security">GSF.Net.Security Namespace</a><br />
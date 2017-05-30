# CertificatePolicyChecker.Trust Method (X509Certificate, CertificatePolicy)
 

Trusts the given certificate, using the given policy for validation.

**Namespace:**&nbsp;<a href="N_GSF_Net_Security">GSF.Net.Security</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Trust(
	<a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> certificate,
	<a href="T_GSF_Net_Security_CertificatePolicy">CertificatePolicy</a> policy
)
```

**VB**<br />
``` VB
Public Sub Trust ( 
	certificate As <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a>,
	policy As <a href="T_GSF_Net_Security_CertificatePolicy">CertificatePolicy</a>
)
```

**C++**<br />
``` C++
public:
void Trust(
	<a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a>^ certificate, 
	<a href="T_GSF_Net_Security_CertificatePolicy">CertificatePolicy</a>^ policy
)
```

**F#**<br />
``` F#
member Trust : 
        certificate : <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> * 
        policy : <a href="T_GSF_Net_Security_CertificatePolicy">CertificatePolicy</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Trust(certificate, policy);
```


#### Parameters
&nbsp;<dl><dt>certificate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">System.Security.Cryptography.X509Certificates.X509Certificate</a><br />The certificate to be trusted.</dd><dt>policy</dt><dd>Type: <a href="T_GSF_Net_Security_CertificatePolicy">GSF.Net.Security.CertificatePolicy</a><br />The policy by which to evaluate the certificate.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Net_Security_CertificatePolicyChecker">CertificatePolicyChecker Class</a><br /><a href="Overload_GSF_Net_Security_CertificatePolicyChecker_Trust">Trust Overload</a><br /><a href="N_GSF_Net_Security">GSF.Net.Security Namespace</a><br />
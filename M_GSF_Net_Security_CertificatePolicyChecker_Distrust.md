# CertificatePolicyChecker.Distrust Method 
 

Removes the given certificate from the list of trusted certificates.

**Namespace:**&nbsp;<a href="N_GSF_Net_Security">GSF.Net.Security</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Distrust(
	<a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> certificate
)
```

**VB**<br />
``` VB
Public Sub Distrust ( 
	certificate As <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a>
)
```

**C++**<br />
``` C++
public:
void Distrust(
	<a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a>^ certificate
)
```

**F#**<br />
``` F#
member Distrust : 
        certificate : <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Distrust(certificate);
```


#### Parameters
&nbsp;<dl><dt>certificate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">System.Security.Cryptography.X509Certificates.X509Certificate</a><br />The certificate to be distrusted.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Net_Security_CertificatePolicyChecker">CertificatePolicyChecker Class</a><br /><a href="N_GSF_Net_Security">GSF.Net.Security Namespace</a><br />
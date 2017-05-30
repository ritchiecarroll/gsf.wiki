# SimpleCertificateChecker.ValidateRemoteCertificate Method (X509Certificate)
 

Validates the given remote certificate to determine if the host is trusted.

**Namespace:**&nbsp;<a href="N_GSF_Net_Security">GSF.Net.Security</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ValidateRemoteCertificate(
	<a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> remoteCertificate
)
```

**VB**<br />
``` VB
Public Function ValidateRemoteCertificate ( 
	remoteCertificate As <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ValidateRemoteCertificate(
	<a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a>^ remoteCertificate
)
```

**F#**<br />
``` F#
member ValidateRemoteCertificate : 
        remoteCertificate : <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function ValidateRemoteCertificate(remoteCertificate);
```


#### Parameters
&nbsp;<dl><dt>remoteCertificate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">System.Security.Cryptography.X509Certificates.X509Certificate</a><br />Certificate of the remote host.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the remote certificate is trusted; false otherwise.

## See Also


#### Reference
<a href="T_GSF_Net_Security_SimpleCertificateChecker">SimpleCertificateChecker Class</a><br /><a href="Overload_GSF_Net_Security_SimpleCertificateChecker_ValidateRemoteCertificate">ValidateRemoteCertificate Overload</a><br /><a href="N_GSF_Net_Security">GSF.Net.Security Namespace</a><br />
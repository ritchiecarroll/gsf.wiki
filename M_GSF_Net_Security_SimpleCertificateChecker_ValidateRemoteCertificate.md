# SimpleCertificateChecker.ValidateRemoteCertificate Method (Object, X509Certificate, X509Chain, SslPolicyErrors)
 

Verifies the remote certificate used for authentication.

**Namespace:**&nbsp;<a href="N_GSF_Net_Security">GSF.Net.Security</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ValidateRemoteCertificate(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> remoteCertificate,
	<a href="http://msdn2.microsoft.com/en-us/library/9bys9et1" target="_blank">X509Chain</a> chain,
	<a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a> errors
)
```

**VB**<br />
``` VB
Public Function ValidateRemoteCertificate ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	remoteCertificate As <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a>,
	chain As <a href="http://msdn2.microsoft.com/en-us/library/9bys9et1" target="_blank">X509Chain</a>,
	errors As <a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ValidateRemoteCertificate(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a>^ remoteCertificate, 
	<a href="http://msdn2.microsoft.com/en-us/library/9bys9et1" target="_blank">X509Chain</a>^ chain, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a> errors
) sealed
```

**F#**<br />
``` F#
abstract ValidateRemoteCertificate : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        remoteCertificate : <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> * 
        chain : <a href="http://msdn2.microsoft.com/en-us/library/9bys9et1" target="_blank">X509Chain</a> * 
        errors : <a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override ValidateRemoteCertificate : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        remoteCertificate : <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">X509Certificate</a> * 
        chain : <a href="http://msdn2.microsoft.com/en-us/library/9bys9et1" target="_blank">X509Chain</a> * 
        errors : <a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function ValidateRemoteCertificate(sender, remoteCertificate, chain, errors);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />An object that contains state information for this validation.</dd><dt>remoteCertificate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9yc7tebx" target="_blank">System.Security.Cryptography.X509Certificates.X509Certificate</a><br />The certificate used to authenticate the remote party.</dd><dt>chain</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9bys9et1" target="_blank">System.Security.Cryptography.X509Certificates.X509Chain</a><br />The chain of certificate authorities associated with the remote certificate.</dd><dt>errors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">System.Net.Security.SslPolicyErrors</a><br />One or more errors associated with the remote certificate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />A flag that determines whether the specified certificate is accepted for authentication.

#### Implements
<a href="M_GSF_Net_Security_ICertificateChecker_ValidateRemoteCertificate">ICertificateChecker.ValidateRemoteCertificate(Object, X509Certificate, X509Chain, SslPolicyErrors)</a><br />

## See Also


#### Reference
<a href="T_GSF_Net_Security_SimpleCertificateChecker">SimpleCertificateChecker Class</a><br /><a href="Overload_GSF_Net_Security_SimpleCertificateChecker_ValidateRemoteCertificate">ValidateRemoteCertificate Overload</a><br /><a href="N_GSF_Net_Security">GSF.Net.Security Namespace</a><br />
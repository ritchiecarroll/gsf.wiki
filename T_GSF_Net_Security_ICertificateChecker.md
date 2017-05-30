# ICertificateChecker Interface
 

Defines the interface for a generic X.509 certificate checker.

**Namespace:**&nbsp;<a href="N_GSF_Net_Security">GSF.Net.Security</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface ICertificateChecker
```

**VB**<br />
``` VB
Public Interface ICertificateChecker
```

**C++**<br />
``` C++
public interface class ICertificateChecker
```

**F#**<br />
``` F#
type ICertificateChecker =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.Net.Security.ICertificateChecker = function();
GSF.Net.Security.ICertificateChecker.createInterface('GSF.Net.Security.ICertificateChecker');
```

The ICertificateChecker type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Security_ICertificateChecker_ReasonForFailure">ReasonForFailure</a></td><td>
Gets the reason why the remote certificate validation failed, or null if certificate validation did not fail.</td></tr></table>&nbsp;
<a href="#icertificatechecker-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Security_ICertificateChecker_ValidateRemoteCertificate">ValidateRemoteCertificate</a></td><td>
Verifies the remote certificate used for authentication.</td></tr></table>&nbsp;
<a href="#icertificatechecker-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Net_Security">GSF.Net.Security Namespace</a><br />
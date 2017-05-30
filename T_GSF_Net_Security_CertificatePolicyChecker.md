# CertificatePolicyChecker Class
 

Certificate checker that validates remote certificates based on certificate policies associated with each certificate.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Net.Security.CertificatePolicyChecker<br />
**Namespace:**&nbsp;<a href="N_GSF_Net_Security">GSF.Net.Security</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class CertificatePolicyChecker : <a href="T_GSF_Net_Security_ICertificateChecker">ICertificateChecker</a>
```

**VB**<br />
``` VB
Public Class CertificatePolicyChecker
	Implements <a href="T_GSF_Net_Security_ICertificateChecker">ICertificateChecker</a>
```

**C++**<br />
``` C++
public ref class CertificatePolicyChecker : <a href="T_GSF_Net_Security_ICertificateChecker">ICertificateChecker</a>
```

**F#**<br />
``` F#
type CertificatePolicyChecker =  
    class
        interface <a href="T_GSF_Net_Security_ICertificateChecker">ICertificateChecker</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Net.Security.CertificatePolicyChecker = function();

Type.createClass(
	'GSF.Net.Security.CertificatePolicyChecker',
	null,
	<a href="T_GSF_Net_Security_ICertificateChecker">GSF.Net.Security.ICertificateChecker</a>);
```

The CertificatePolicyChecker type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Security_CertificatePolicyChecker__ctor">CertificatePolicyChecker</a></td><td>
Creates a new instance of the CertificatePolicyChecker class.</td></tr></table>&nbsp;
<a href="#certificatepolicychecker-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Security_CertificatePolicyChecker_DefaultCertificatePolicy">DefaultCertificatePolicy</a></td><td>
Gets the default certificate policy used to validate certificates that do not have their own certificate policy.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Security_CertificatePolicyChecker_ReasonForFailure">ReasonForFailure</a></td><td>
Gets the reason why the remote certificate validation failed, or null if certificate validation did not fail.</td></tr></table>&nbsp;
<a href="#certificatepolicychecker-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Security_CertificatePolicyChecker_Distrust">Distrust</a></td><td>
Removes the given certificate from the list of trusted certificates.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Security_CertificatePolicyChecker_DistrustAll">DistrustAll</a></td><td>
Removes all certificates from the list of trusted certificates.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Security_CertificatePolicyChecker_GetTrustedCertificate">GetTrustedCertificate</a></td><td>
Searches the list of trusted certificates for a certificate that matches the given remote certificate.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Security_CertificatePolicyChecker_Trust">Trust(X509Certificate)</a></td><td>
Trusts the given certificate, using the default policy for validation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Security_CertificatePolicyChecker_Trust_1">Trust(X509Certificate, CertificatePolicy)</a></td><td>
Trusts the given certificate, using the given policy for validation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Security_CertificatePolicyChecker_ValidateRemoteCertificate">ValidateRemoteCertificate</a></td><td>
Verifies the remote certificate used for authentication.</td></tr></table>&nbsp;
<a href="#certificatepolicychecker-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#certificatepolicychecker-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Net_Security">GSF.Net.Security Namespace</a><br />
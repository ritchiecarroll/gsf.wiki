# Cipher Class
 

Provides general use cryptographic functions.

Provides general use cryptographic functions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Security.Cryptography.Cipher<br />
**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Cipher
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class Cipher
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class Cipher abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type Cipher =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Cipher = function();

Type.createClass(
	'GSF.Security.Cryptography.Cipher');
```

The Cipher type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Cipher_SystemAllowsManagedEncryption">SystemAllowsManagedEncryption</a></td><td>
Gets a flag that determines if system will allow use of managed, i.e., non-FIPS compliant, security algorithms.</td></tr></table>&nbsp;
<a href="#cipher-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_CreateAes">CreateAes</a></td><td>
Creates an <a href="http://msdn2.microsoft.com/en-us/library/bb352381" target="_blank">Aes</a> encryption algorithm that respects current FIPS setting.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_CreateSHA1">CreateSHA1</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/tect1b2d" target="_blank">SHA1</a> hashing algorithm that respects current FIPS setting.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_CreateSHA256">CreateSHA256</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/9x979460" target="_blank">SHA256</a> hashing algorithm that respects current FIPS setting.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_CreateSHA384">CreateSHA384</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/3fwfhhb3" target="_blank">SHA384</a> hashing algorithm that respects current FIPS setting.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_CreateSHA512">CreateSHA512</a></td><td>
Creates a <a href="http://msdn2.microsoft.com/en-us/library/kxzzak1k" target="_blank">SHA512</a> hashing algorithm that respects current FIPS setting.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Decrypt_3">Decrypt(Byte[], String, CipherStrength)</a></td><td>
Returns a binary array of decrypted data for the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Decrypt_6">Decrypt(String, String, CipherStrength)</a></td><td>
Returns a decrypted string from a Base64 encoded string of binary encrypted data from the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Decrypt">Decrypt(Byte[], Byte[], Byte[], CipherStrength)</a></td><td>
Returns a binary array of decrypted data for the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Decrypt_4">Decrypt(Stream, Byte[], Byte[], CipherStrength)</a></td><td>
Returns a stream of decrypted data for the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Decrypt_2">Decrypt(Byte[], Int32, Int32, String, CipherStrength)</a></td><td>
Returns a binary array of decrypted data for the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Decrypt_1">Decrypt(Byte[], Int32, Int32, Byte[], Byte[], CipherStrength)</a></td><td>
Returns a binary array of decrypted data for the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Decrypt_5">Decrypt(Stream, Stream, Byte[], Byte[], CipherStrength, Action(ProcessProgress(Int64)))</a></td><td>
Decrypts input stream onto output stream for the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_DecryptFile">DecryptFile</a></td><td>
Creates a decrypted file from source file data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Encrypt_3">Encrypt(Byte[], String, CipherStrength)</a></td><td>
Returns a binary array of encrypted data for the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Encrypt_6">Encrypt(String, String, CipherStrength)</a></td><td>
Returns a Base64 encoded string of the returned binary array of the encrypted data, generated with the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Encrypt">Encrypt(Byte[], Byte[], Byte[], CipherStrength)</a></td><td>
Returns a binary array of encrypted data for the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Encrypt_4">Encrypt(Stream, Byte[], Byte[], CipherStrength)</a></td><td>
Returns a stream of encrypted data for the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Encrypt_2">Encrypt(Byte[], Int32, Int32, String, CipherStrength)</a></td><td>
Returns a binary array of encrypted data for the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Encrypt_1">Encrypt(Byte[], Int32, Int32, Byte[], Byte[], CipherStrength)</a></td><td>
Returns a binary array of encrypted data for the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_Encrypt_5">Encrypt(Stream, Stream, Byte[], Byte[], CipherStrength, Action(ProcessProgress(Int64)))</a></td><td>
Encrypts input stream onto output stream for the given parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_EncryptFile">EncryptFile</a></td><td>
Creates an encrypted file from source file data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_ExportKeyIV">ExportKeyIV</a></td><td>
Exports a key and initialization vector from the local system key cache.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_FlushCache">FlushCache</a></td><td>
Blocks current thread and waits for any pending save of local system key cache to complete.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_GetPasswordHash">GetPasswordHash</a></td><td>
Gets the Base64 encoded SHA-256 hash of given user password.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_ImportKeyIV">ImportKeyIV</a></td><td>
Imports a key and initialization vector into the local system key cache.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_KeyIVExists">KeyIVExists</a></td><td>
Determines if a key and initialization vector exists for the given *password* in the local system key cache.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Cipher_ReloadCache">ReloadCache</a></td><td>
Manually loads keys into the local system key cache.</td></tr></table>&nbsp;
<a href="#cipher-class">Back to Top</a>

## Remarks
This class exists to simplify usage of basic cryptography functionality.

## Remarks
This class exists to simplify usage of basic cryptography functionality.

## See Also


#### Reference
<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />
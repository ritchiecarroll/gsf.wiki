# Cipher.Encrypt Method (Stream, Stream, Byte[], Byte[], CipherStrength, Action(ProcessProgress(Int64)))
 

Encrypts input stream onto output stream for the given parameters.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Encrypt(
	this <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> destination,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] key,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] iv,
	<a href="T_GSF_Security_Cryptography_CipherStrength">CipherStrength</a> strength,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a>>> progressHandler
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub Encrypt ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	destination As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	key As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	iv As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	strength As <a href="T_GSF_Security_Cryptography_CipherStrength">CipherStrength</a>,
	progressHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>))
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void Encrypt(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ destination, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ key, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ iv, 
	<a href="T_GSF_Security_Cryptography_CipherStrength">CipherStrength</a> strength, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a>>^>^ progressHandler
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Encrypt : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        destination : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        key : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        iv : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        strength : <a href="T_GSF_Security_Cryptography_CipherStrength">CipherStrength</a> * 
        progressHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="T_GSF_ProcessProgress_1">ProcessProgress</a><<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a>>> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Cipher.Encrypt = function(source, destination, key, iv, strength, progressHandler);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Source stream that contains data to encrypt.</dd><dt>destination</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Destination stream used to hold encrypted data.</dd><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Encryption key to use to encrypt stream.</dd><dt>iv</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Initialization vector to use to encrypt stream.</dd><dt>strength</dt><dd>Type: <a href="T_GSF_Security_Cryptography_CipherStrength">GSF.Security.Cryptography.CipherStrength</a><br />Cryptographic strength to use when encrypting stream.</dd><dt>progressHandler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_GSF_ProcessProgress_1">ProcessProgress</a>(<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>))<br />Optional delegate to handle progress updates for encrypting large streams.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Cipher">Cipher Class</a><br /><a href="Overload_GSF_Security_Cryptography_Cipher_Encrypt">Encrypt Overload</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />
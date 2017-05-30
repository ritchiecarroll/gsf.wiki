# Cipher.Encrypt Method (Stream, Byte[], Byte[], CipherStrength)
 

Returns a stream of encrypted data for the given parameters.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a> Encrypt(
	this <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] key,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] iv,
	<a href="T_GSF_Security_Cryptography_CipherStrength">CipherStrength</a> strength
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function Encrypt ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	key As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	iv As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	strength As <a href="T_GSF_Security_Cryptography_CipherStrength">CipherStrength</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a>^ Encrypt(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ source, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ key, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ iv, 
	<a href="T_GSF_Security_Cryptography_CipherStrength">CipherStrength</a> strength
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Encrypt : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        key : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        iv : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        strength : <a href="T_GSF_Security_Cryptography_CipherStrength">CipherStrength</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Cipher.Encrypt = function(source, key, iv, strength);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Source stream that contains data to encrypt.</dd><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Encryption key to use to encrypt stream.</dd><dt>iv</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Initialization vector to use to encrypt stream.</dd><dt>strength</dt><dd>Type: <a href="T_GSF_Security_Cryptography_CipherStrength">GSF.Security.Cryptography.CipherStrength</a><br />Cryptographic strength to use when encrypting stream.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a><br />An encrypted version of the source stream.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
This returns a memory stream of the encrypted results, if the incoming stream is very large this will consume a large amount of memory. In this case use the overload that takes the destination stream as a parameter instead.

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_Cipher">Cipher Class</a><br /><a href="Overload_GSF_Security_Cryptography_Cipher_Encrypt">Encrypt Overload</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />
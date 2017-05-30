# SymmetricAlgorithmExtensions.Encrypt Method (SymmetricAlgorithm, Stream, Stream, Byte[], Byte[])
 

Encrypts input stream onto output stream for the given parameters.

**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Encrypt(
	this <a href="http://msdn2.microsoft.com/en-us/library/d5b5ddwt" target="_blank">SymmetricAlgorithm</a> algorithm,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> destination,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] key,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] iv
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub Encrypt ( 
	algorithm As <a href="http://msdn2.microsoft.com/en-us/library/d5b5ddwt" target="_blank">SymmetricAlgorithm</a>,
	source As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	destination As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	key As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	iv As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void Encrypt(
	<a href="http://msdn2.microsoft.com/en-us/library/d5b5ddwt" target="_blank">SymmetricAlgorithm</a>^ algorithm, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ destination, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ key, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ iv
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member Encrypt : 
        algorithm : <a href="http://msdn2.microsoft.com/en-us/library/d5b5ddwt" target="_blank">SymmetricAlgorithm</a> * 
        source : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        destination : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        key : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        iv : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.SymmetricAlgorithmExtensions.Encrypt = function(algorithm, source, destination, key, iv);
```


#### Parameters
&nbsp;<dl><dt>algorithm</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/d5b5ddwt" target="_blank">System.Security.Cryptography.SymmetricAlgorithm</a><br /><a href="http://msdn2.microsoft.com/en-us/library/d5b5ddwt" target="_blank">SymmetricAlgorithm</a> to use for encryption.</dd><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Source stream that contains data to encrypt.</dd><dt>destination</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Destination stream used to hold encrypted data.</dd><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The secret key to use for the symmetric algorithm.</dd><dt>iv</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The initialization vector to use for the symmetric algorithm.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/d5b5ddwt" target="_blank">SymmetricAlgorithm</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Security_Cryptography_SymmetricAlgorithmExtensions">SymmetricAlgorithmExtensions Class</a><br /><a href="Overload_GSF_Security_Cryptography_SymmetricAlgorithmExtensions_Encrypt">Encrypt Overload</a><br /><a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />
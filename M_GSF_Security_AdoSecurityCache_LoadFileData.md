# AdoSecurityCache.LoadFileData Method 
 

Handles deserialization of file from disk; virtual method allows customization (e.g., pre-load decryption and/or data merge).

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] LoadFileData(
	<a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> fileStream
)
```

**VB**<br />
``` VB
Protected Overrides Function LoadFileData ( 
	fileStream As <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
protected:
virtual array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ LoadFileData(
	<a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>^ fileStream
) override
```

**F#**<br />
``` F#
abstract LoadFileData : 
        fileStream : <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 
override LoadFileData : 
        fileStream : <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 
```

**JavaScript**<br />
``` JavaScript
function LoadFileData(fileStream);
```


#### Parameters
&nbsp;<dl><dt>fileStream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">System.IO.FileStream</a><br /><a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> used to deserialize data.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />Deserialized file data.

## Remarks
Consumers overriding this method should not directly call <a href="P_GSF_IO_InterprocessCache_FileData">FileData</a> property to avoid potential dead-locks.

## See Also


#### Reference
<a href="T_GSF_Security_AdoSecurityCache">AdoSecurityCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />
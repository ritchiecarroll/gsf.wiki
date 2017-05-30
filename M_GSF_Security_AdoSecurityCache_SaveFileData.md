# AdoSecurityCache.SaveFileData Method 
 

Handles serialization of file to disk; virtual method allows customization (e.g., pre-save encryption and/or data merge).

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void SaveFileData(
	<a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> fileStream,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] fileData
)
```

**VB**<br />
``` VB
Protected Overrides Sub SaveFileData ( 
	fileStream As <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>,
	fileData As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
)
```

**C++**<br />
``` C++
protected:
virtual void SaveFileData(
	<a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>^ fileStream, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ fileData
) override
```

**F#**<br />
``` F#
abstract SaveFileData : 
        fileStream : <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> * 
        fileData : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> unit 
override SaveFileData : 
        fileStream : <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> * 
        fileData : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> unit 
```

**JavaScript**<br />
``` JavaScript
function SaveFileData(fileStream, fileData);
```


#### Parameters
&nbsp;<dl><dt>fileStream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">System.IO.FileStream</a><br /><a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> used to serialize data.</dd><dt>fileData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />File data to be serialized.</dd></dl>

## Remarks
Consumers overriding this method should not directly call <a href="P_GSF_IO_InterprocessCache_FileData">FileData</a> property to avoid potential dead-locks.

## See Also


#### Reference
<a href="T_GSF_Security_AdoSecurityCache">AdoSecurityCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />
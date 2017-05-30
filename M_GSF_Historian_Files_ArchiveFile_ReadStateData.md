# ArchiveFile.ReadStateData Method 
 

Reads <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> for the specified *historianID*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] ReadStateData(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID
)
```

**VB**<br />
``` VB
Public Function ReadStateData ( 
	historianID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
```

**C++**<br />
``` C++
public:
virtual array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ ReadStateData(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID
) sealed
```

**F#**<br />
``` F#
abstract ReadStateData : 
        historianID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 
override ReadStateData : 
        historianID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] 
```

**JavaScript**<br />
``` JavaScript
function ReadStateData(historianID);
```


#### Parameters
&nbsp;<dl><dt>historianID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Historian identifier.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]<br />A <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> array containing <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> of <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> if found; otherwise null.

#### Implements
<a href="M_GSF_Historian_IArchive_ReadStateData">IArchive.ReadStateData(Int32)</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
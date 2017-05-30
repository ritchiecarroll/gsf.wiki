# ArchiveFile.MaximumDataBlocks Method 
 

Returns the number of <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s an <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> can have.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaximumDataBlocks(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> fileSize,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> blockSize
)
```

**VB**<br />
``` VB
Public Shared Function MaximumDataBlocks ( 
	fileSize As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	blockSize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaximumDataBlocks(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> fileSize, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> blockSize
)
```

**F#**<br />
``` F#
static member MaximumDataBlocks : 
        fileSize : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        blockSize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.ArchiveFile.MaximumDataBlocks = function(fileSize, blockSize);
```


#### Parameters
&nbsp;<dl><dt>fileSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Size (in MB) of the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</dd><dt>blockSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Size (in KB) of the <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s in the <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A 32-bit signed integer for the number of <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a>s an <a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile</a> can have.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_ArchiveFile">ArchiveFile Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
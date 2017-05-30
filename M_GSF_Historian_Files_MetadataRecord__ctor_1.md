# MetadataRecord Constructor (Int32, MetadataFileLegacyMode, Byte[], Int32, Int32)
 

Initializes a new instance of the <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public MetadataRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID,
	<a href="T_GSF_Historian_Files_MetadataFileLegacyMode">MetadataFileLegacyMode</a> legacyMode,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**VB**<br />
``` VB
Public Sub New ( 
	historianID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	legacyMode As <a href="T_GSF_Historian_Files_MetadataFileLegacyMode">MetadataFileLegacyMode</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
MetadataRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> historianID, 
	<a href="T_GSF_Historian_Files_MetadataFileLegacyMode">MetadataFileLegacyMode</a> legacyMode, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
new : 
        historianID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        legacyMode : <a href="T_GSF_Historian_Files_MetadataFileLegacyMode">MetadataFileLegacyMode</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> MetadataRecord
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.MetadataRecord = function(historianID, legacyMode, buffer, startIndex, length);
```


#### Parameters
&nbsp;<dl><dt>historianID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Historian identifier of <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.</dd><dt>legacyMode</dt><dd>Type: <a href="T_GSF_Historian_Files_MetadataFileLegacyMode">GSF.Historian.Files.MetadataFileLegacyMode</a><br />Legacy mode of <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Binary image to be used for initializing <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0-based starting index of initialization data in the *buffer*.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Valid number of bytes in *buffer* from *startIndex*.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord Class</a><br /><a href="Overload_GSF_Historian_Files_MetadataRecord__ctor">MetadataRecord Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
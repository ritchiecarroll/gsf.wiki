# MetadataFile.Read Method (String)
 

Reads <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>s that matches the *searchPattern*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>> Read(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> searchPattern
)
```

**VB**<br />
``` VB
Public Function Read ( 
	searchPattern As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>^>^ Read(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ searchPattern
)
```

**F#**<br />
``` F#
member Read : 
        searchPattern : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>> 

```

**JavaScript**<br />
``` JavaScript
function Read(searchPattern);
```


#### Parameters
&nbsp;<dl><dt>searchPattern</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Comma or semi-colon delimited list of IDs or text for which the matching <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>s are to be retrieved.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>)<br />An <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> object of <a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord</a>.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile Class</a><br /><a href="Overload_GSF_Historian_Files_MetadataFile_Read">Read Overload</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />
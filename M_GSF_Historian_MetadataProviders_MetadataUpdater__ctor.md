# MetadataUpdater Constructor 
 

Initializes a new instance of the <a href="T_GSF_Historian_MetadataProviders_MetadataUpdater">MetadataUpdater</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public MetadataUpdater(
	<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> metadata
)
```

**VB**<br />
``` VB
Public Sub New ( 
	metadata As <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>
)
```

**C++**<br />
``` C++
public:
MetadataUpdater(
	<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>^ metadata
)
```

**F#**<br />
``` F#
new : 
        metadata : <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> -> MetadataUpdater
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.MetadataProviders.MetadataUpdater = function(metadata);
```


#### Parameters
&nbsp;<dl><dt>metadata</dt><dd>Type: <a href="T_GSF_Historian_Files_MetadataFile">GSF.Historian.Files.MetadataFile</a><br /><a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> that is to be updated.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*metadata* is null</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_MetadataUpdater">MetadataUpdater Class</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />
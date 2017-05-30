# MetadataProviderBase.Refresh Method 
 

Refreshes the <a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a> from an external source.

**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Refresh()
```

**VB**<br />
``` VB
Public Function Refresh As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Refresh() sealed
```

**F#**<br />
``` F#
abstract Refresh : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override Refresh : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function Refresh();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the <a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a> is refreshed; otherwise false.

#### Implements
<a href="M_GSF_Historian_MetadataProviders_IMetadataProvider_Refresh">IMetadataProvider.Refresh()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td><a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a> is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase Class</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />
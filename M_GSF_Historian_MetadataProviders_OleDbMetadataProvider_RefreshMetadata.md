# OleDbMetadataProvider.RefreshMetadata Method 
 

Refreshes the <a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a> from an OLE DB data store.

**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void RefreshMetadata()
```

**VB**<br />
``` VB
Protected Overrides Sub RefreshMetadata
```

**C++**<br />
``` C++
protected:
virtual void RefreshMetadata() override
```

**F#**<br />
``` F#
abstract RefreshMetadata : unit -> unit 
override RefreshMetadata : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function RefreshMetadata();
```


## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td><a href="P_GSF_Historian_MetadataProviders_OleDbMetadataProvider_ConnectionString">ConnectionString</a> or <a href="P_GSF_Historian_MetadataProviders_OleDbMetadataProvider_SelectString">SelectString</a> is set to a null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_OleDbMetadataProvider">OleDbMetadataProvider Class</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />
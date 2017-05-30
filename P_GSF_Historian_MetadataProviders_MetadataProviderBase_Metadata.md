# MetadataProviderBase.Metadata Property 
 

Gets or sets the <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> to be refreshed by the metadata provider.

**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> Metadata { get; set; }
```

**VB**<br />
``` VB
Public Property Metadata As <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>^ Metadata {
	<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>^ get () sealed;
	void set (<a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>^ value) sealed;
}
```

**F#**<br />
``` F#
abstract Metadata : <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> with get, set
override Metadata : <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Metadata();
function set_Metadata(value);
```


#### Property Value
Type: <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a>

#### Implements
<a href="P_GSF_Historian_MetadataProviders_IMetadataProvider_Metadata">IMetadataProvider.Metadata</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase Class</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />
# MetadataProviderBase.RefreshInterval Property 
 

Gets or sets the interval in minutes at which the <a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a> if to be refreshed automatically.

**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RefreshInterval { get; set; }
```

**VB**<br />
``` VB
Public Property RefreshInterval As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RefreshInterval {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract RefreshInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
override RefreshInterval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_RefreshInterval();
function set_RefreshInterval(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_Historian_MetadataProviders_IMetadataProvider_RefreshInterval">IMetadataProvider.RefreshInterval</a><br />

## Remarks
Set RefreshInterval to -1 to disable auto <a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_Refresh">Refresh()</a>.

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase Class</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />
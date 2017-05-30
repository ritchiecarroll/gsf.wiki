# MetadataProviderBase.RefreshTimeout Property 
 

Gets or sets the number of seconds to wait for the <a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_Refresh">Refresh()</a> to complete.

**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RefreshTimeout { get; set; }
```

**VB**<br />
``` VB
Public Property RefreshTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RefreshTimeout {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract RefreshTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
override RefreshTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_RefreshTimeout();
function set_RefreshTimeout(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_Historian_MetadataProviders_IMetadataProvider_RefreshTimeout">IMetadataProvider.RefreshTimeout</a><br />

## Remarks
Set RefreshTimeout to -1 to wait indefinitely on <a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_Refresh">Refresh()</a>.

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase Class</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />
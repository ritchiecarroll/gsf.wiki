# MetadataProviderBase.MetadataRefreshComplete Event
 

Occurs when <a href="M_GSF_Historian_MetadataProviders_MetadataProviderBase_Refresh">Refresh()</a> of <a href="P_GSF_Historian_MetadataProviders_MetadataProviderBase_Metadata">Metadata</a> is completed.

**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a> MetadataRefreshComplete
```

**VB**<br />
``` VB
Public Event MetadataRefreshComplete As <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ MetadataRefreshComplete {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ value);
}
```

**F#**<br />
``` F#
abstract MetadataRefreshComplete : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>
override MetadataRefreshComplete : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>
```

**JavaScript**<br />
``` JavaScript
function add_MetadataRefreshComplete(value);
function remove_MetadataRefreshComplete(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">System.EventHandler</a>

#### Implements
<a href="E_GSF_Historian_MetadataProviders_IMetadataProvider_MetadataRefreshComplete">IMetadataProvider.MetadataRefreshComplete</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_MetadataProviderBase">MetadataProviderBase Class</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />
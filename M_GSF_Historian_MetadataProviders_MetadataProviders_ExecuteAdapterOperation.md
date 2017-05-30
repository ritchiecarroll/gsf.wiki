# MetadataProviders.ExecuteAdapterOperation Method 
 

Executes <a href="M_GSF_Historian_MetadataProviders_IMetadataProvider_Refresh">Refresh()</a> on the specified metadata provider *adapter*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void ExecuteAdapterOperation(
	<a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a> adapter,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> data
)
```

**VB**<br />
``` VB
Protected Overrides Sub ExecuteAdapterOperation ( 
	adapter As <a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a>,
	data As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
protected:
virtual void ExecuteAdapterOperation(
	<a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a>^ adapter, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ data
) override
```

**F#**<br />
``` F#
abstract ExecuteAdapterOperation : 
        adapter : <a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a> * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
override ExecuteAdapterOperation : 
        adapter : <a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a> * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ExecuteAdapterOperation(adapter, data);
```


#### Parameters
&nbsp;<dl><dt>adapter</dt><dd>Type: <a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">GSF.Historian.MetadataProviders.IMetadataProvider</a><br />An <a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a> object.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br /><a href="http://msdn2.microsoft.com/en-us/library/179ty784" target="_blank">Name</a> of the *adapter*.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_MetadataProviders">MetadataProviders Class</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />
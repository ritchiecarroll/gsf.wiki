# AllAdaptersCollection.TryCreateAdapter Method 
 

This method is not implemented in <a href="T_GSF_TimeSeries_Adapters_AllAdaptersCollection">AllAdaptersCollection</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryCreateAdapter(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> adapterRow,
	out <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a> adapter
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public Overrides Function TryCreateAdapter ( 
	adapterRow As <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef adapter As <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryCreateAdapter(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>^ adapterRow, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a>^% adapter
) override
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract TryCreateAdapter : 
        adapterRow : <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> * 
        adapter : <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
override TryCreateAdapter : 
        adapterRow : <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> * 
        adapter : <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">IAdapterCollection</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function TryCreateAdapter(adapterRow, adapter);
```


#### Parameters
&nbsp;<dl><dt>adapterRow</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">System.Data.DataRow</a><br />\[Missing <param name="adapterRow"/> documentation for "M:GSF.TimeSeries.Adapters.AllAdaptersCollection.TryCreateAdapter(System.Data.DataRow,GSF.TimeSeries.Adapters.IAdapterCollection@)"\]</dd><dt>adapter</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IAdapterCollection">GSF.TimeSeries.Adapters.IAdapterCollection</a><br />\[Missing <param name="adapter"/> documentation for "M:GSF.TimeSeries.Adapters.AllAdaptersCollection.TryCreateAdapter(System.Data.DataRow,GSF.TimeSeries.Adapters.IAdapterCollection@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.TimeSeries.Adapters.AllAdaptersCollection.TryCreateAdapter(System.Data.DataRow,GSF.TimeSeries.Adapters.IAdapterCollection@)"\]

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AllAdaptersCollection">AllAdaptersCollection Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />
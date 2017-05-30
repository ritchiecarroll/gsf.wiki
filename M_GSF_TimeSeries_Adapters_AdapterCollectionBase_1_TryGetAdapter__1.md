# AdapterCollectionBase(*T*).TryGetAdapter(*TValue*) Method 
 

Attempts to get the adapter with the specified *value* given *testItem* function.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetAdapter<TValue>(
	TValue value,
	<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><T, TValue, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> testItem,
	out T adapter
)

```

**VB**<br />
``` VB
Protected Overridable Function TryGetAdapter(Of TValue) ( 
	value As TValue,
	testItem As <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(Of T, TValue, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>),
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef adapter As T
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
generic<typename TValue>
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetAdapter(
	TValue value, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><T, TValue, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>>^ testItem, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] T% adapter
)
```

**F#**<br />
``` F#
abstract TryGetAdapter : 
        value : 'TValue * 
        testItem : <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><'T, 'TValue, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> * 
        adapter : 'T byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override TryGetAdapter : 
        value : 'TValue * 
        testItem : <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><'T, 'TValue, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>> * 
        adapter : 'T byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *TValue*<br />Value of adapter to get.</dd><dt>testItem</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">*T*</a>, *TValue*, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>)<br />Function delegate used to test item *value*.</dd><dt>adapter</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">*T*</a><br />Adapter reference if found; otherwise null.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TValue</dt><dd>\[Missing <typeparam name="TValue"/> documentation for "M:GSF.TimeSeries.Adapters.AdapterCollectionBase`1.TryGetAdapter``1(``0,System.Func{`0,``0,System.Boolean},`0@)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if adapter with the specified *value* was found; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />
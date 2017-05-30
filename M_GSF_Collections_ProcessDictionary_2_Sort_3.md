# ProcessDictionary(*TKey*, *TValue*).Sort Method (Int32, Int32, IComparer(KeyValuePair(*TKey*, *TValue*)))<a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> is based on a <a href="T_GSF_Collections_DictionaryList_2">DictionaryList(TKey, TValue)</a> which is already sorted, so calling this function has no effect. As a result this function is marked as hidden from the editor.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public override void Sort(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count,
	<a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>> comparer
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public Overrides Sub Sort ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	comparer As <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(Of TKey, TValue))
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual void Sort(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count, 
	<a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>^ comparer
) override
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract Sort : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        comparer : <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><'TKey, 'TValue>> -> unit 
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
override Sort : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        comparer : <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><'TKey, 'TValue>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Sort(index, count, comparer);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based starting index of the range to search.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the range to search.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(<a href="T_GSF_Collections_ProcessDictionary_2">*TKey*</a>, <a href="T_GSF_Collections_ProcessDictionary_2">*TValue*</a>))<br />The Generic.IComparer implementation to use when comparing elements -or- null to use the default comparer: Generic.Comparer(Of T).Default</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue) Class</a><br /><a href="Overload_GSF_Collections_ProcessDictionary_2_Sort">Sort Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />
# PagedList(*T*) Constructor 
 

Creates a new <a href="T_GSF_Collections_PagedList_1">PagedList(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public PagedList(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> source,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> page,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> pageSize
)
```

**VB**<br />
``` VB
Public Sub New ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T),
	page As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	pageSize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
PagedList(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> page, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> pageSize
)
```

**F#**<br />
``` F#
new : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> * 
        page : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        pageSize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> PagedList
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.PagedList = function(source, page, pageSize);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Collections_PagedList_1">*T*</a>)<br />Source enumeration to paginate.</dd><dt>page</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Page number (1-based).</dd><dt>pageSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Page size.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Collections_PagedList_1">PagedList(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />
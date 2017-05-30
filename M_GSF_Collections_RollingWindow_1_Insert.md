# RollingWindow(*T*).Insert Method 
 

Inserts an item to the <a href="T_GSF_Collections_RollingWindow_1">RollingWindow(T)</a> at the specified index.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Insert(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	T item
)
```

**VB**<br />
``` VB
Public Sub Insert ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	item As T
)
```

**C++**<br />
``` C++
public:
virtual void Insert(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	T item
) sealed
```

**F#**<br />
``` F#
abstract Insert : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'T -> unit 
override Insert : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : 'T -> unit 
```

**JavaScript**<br />
``` JavaScript
function Insert(index, item);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index at which *item* should be inserted.</dd><dt>item</dt><dd>Type: <a href="T_GSF_Collections_RollingWindow_1">*T*</a><br />The object to insert into the <a href="T_GSF_Collections_RollingWindow_1">RollingWindow(T)</a>.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/8zsfbxz8" target="_blank">IList(T).Insert(Int32, T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is not a valid index in the <a href="T_GSF_Collections_RollingWindow_1">RollingWindow(T)</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Rolling window is full (<a href="P_GSF_Collections_RollingWindow_1_Count">Count</a> = <a href="P_GSF_Collections_RollingWindow_1_WindowSize">WindowSize</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_RollingWindow_1">RollingWindow(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />
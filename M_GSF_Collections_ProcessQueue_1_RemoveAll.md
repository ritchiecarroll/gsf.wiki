# ProcessQueue(*T*).RemoveAll Method 
 

Removes the all the elements that match the conditions defined by the specified predicate.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RemoveAll(
	<a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><T> match
)
```

**VB**<br />
``` VB
Public Overridable Function RemoveAll ( 
	match As <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a>(Of T)
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RemoveAll(
	<a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><T>^ match
)
```

**F#**<br />
``` F#
abstract RemoveAll : 
        match : <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override RemoveAll : 
        match : <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function RemoveAll(match);
```


#### Parameters
&nbsp;<dl><dt>match</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />The Predicate delegate that defines the conditions of the elements to remove.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The number of elements removed from the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>match is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />
# ProcessQueue(*T*).FindAll Method 
 

Retrieves all elements that match the conditions defined by the specified predicate.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><T> FindAll(
	<a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><T> match
)
```

**VB**<br />
``` VB
Public Overridable Function FindAll ( 
	match As <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a>(Of T)
) As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of T)
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><T>^ FindAll(
	<a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><T>^ match
)
```

**F#**<br />
``` F#
abstract FindAll : 
        match : <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><'T> 
override FindAll : 
        match : <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><'T> 
```

**JavaScript**<br />
``` JavaScript
function FindAll(match);
```


#### Parameters
&nbsp;<dl><dt>match</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />The Predicate delegate that defines the conditions of the elements to search for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />A generic list containing all elements that match the conditions defined by the specified predicate, if found; otherwise, an empty list.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>match is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />
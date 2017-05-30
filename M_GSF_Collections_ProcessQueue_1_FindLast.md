# ProcessQueue(*T*).FindLast Method 
 

Searches for an element that matches the conditions defined by the specified predicate, and returns the last occurrence within the entire <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual T FindLast(
	<a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><T> match
)
```

**VB**<br />
``` VB
Public Overridable Function FindLast ( 
	match As <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a>(Of T)
) As T
```

**C++**<br />
``` C++
public:
virtual T FindLast(
	<a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><T>^ match
)
```

**F#**<br />
``` F#
abstract FindLast : 
        match : <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><'T> -> 'T 
override FindLast : 
        match : <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><'T> -> 'T 
```

**JavaScript**<br />
``` JavaScript
function FindLast(match);
```


#### Parameters
&nbsp;<dl><dt>match</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />The Predicate delegate that defines the conditions of the element to search for.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Collections_ProcessQueue_1">*T*</a><br />The last element that matches the conditions defined by the specified predicate, if found; otherwise, the default value for type T.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>match is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />
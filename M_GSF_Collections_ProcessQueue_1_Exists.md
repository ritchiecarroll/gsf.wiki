# ProcessQueue(*T*).Exists Method 
 

Determines whether the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> contains elements that match the conditions defined by the specified predicate.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Exists(
	<a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><T> match
)
```

**VB**<br />
``` VB
Public Overridable Function Exists ( 
	match As <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a>(Of T)
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Exists(
	<a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><T>^ match
)
```

**F#**<br />
``` F#
abstract Exists : 
        match : <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override Exists : 
        match : <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function Exists(match);
```


#### Parameters
&nbsp;<dl><dt>match</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />The Predicate delegate that defines the conditions of the elements to search for.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True, if the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> contains one or more elements that match the conditions defined by the specified predicate; otherwise, false.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>match is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />
# ProcessQueue(*T*).Sort Method 
 

Sorts the elements in the entire <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>, using the default comparer.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Sort()
```

**VB**<br />
``` VB
Public Overridable Sub Sort
```

**C++**<br />
``` C++
public:
virtual void Sort()
```

**F#**<br />
``` F#
abstract Sort : unit -> unit 
override Sort : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Sort();
```


## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>The default comparer, Generic.Comparer.Default, cannot find an implementation of the IComparable generic interface or the IComparable interface for type T.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="Overload_GSF_Collections_ProcessQueue_1_Sort">Sort Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />
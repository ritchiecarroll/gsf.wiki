# Common.Min(*T*) Method 
 

Returns the smallest item from a list of parameters.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T Min<T>(
	params T[] itemList
)

```

**VB**<br />
``` VB
Public Shared Function Min(Of T) ( 
	ParamArray itemList As T()
) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
static T Min(
	... array<T>^ itemList
)
```

**F#**<br />
``` F#
static member Min : 
        itemList : 'T[] -> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>itemList</dt><dd>Type: *T*[]<br />A variable number of parameters of the specified type.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Return type <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> that is the minimum value in the *itemList*.</dd></dl>

#### Return Value
Type: *T*<br />Result is the minimum value of type <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> in the *itemList*.

## See Also


#### Reference
<a href="T_GSF_Common">Common Class</a><br /><a href="N_GSF">GSF Namespace</a><br />
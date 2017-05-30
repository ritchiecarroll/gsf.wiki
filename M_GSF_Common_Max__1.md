# Common.Max(*T*) Method 
 

Returns the largest item from a list of parameters.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T Max<T>(
	params T[] itemList
)

```

**VB**<br />
``` VB
Public Shared Function Max(Of T) ( 
	ParamArray itemList As T()
) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
static T Max(
	... array<T>^ itemList
)
```

**F#**<br />
``` F#
static member Max : 
        itemList : 'T[] -> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>itemList</dt><dd>Type: *T*[]<br />A variable number of parameters of the specified type .</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Return type <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> that is the maximum value in the *itemList*.</dd></dl>

#### Return Value
Type: *T*<br />Result is the maximum value of type <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> in the *itemList*.

## See Also


#### Reference
<a href="T_GSF_Common">Common Class</a><br /><a href="N_GSF">GSF Namespace</a><br />
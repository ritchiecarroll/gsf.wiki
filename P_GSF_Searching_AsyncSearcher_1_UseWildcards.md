# AsyncSearcher(*TSearch*).UseWildcards Property 
 

Gets or sets the flag that determines whether to process `*`, `?`, and `-` characters as wildcards.

**Namespace:**&nbsp;<a href="N_GSF_Searching">GSF.Searching</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseWildcards { get; set; }
```

**VB**<br />
``` VB
Public Property UseWildcards As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseWildcards {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member UseWildcards : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_UseWildcards();
function set_UseWildcards(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
The <a href="P_GSF_Searching_AsyncSearcher_1_UseRegex">UseRegex</a> property supercedes this property. In order to use wildcards, `UseRegex` must be set to `false`.

## See Also


#### Reference
<a href="T_GSF_Searching_AsyncSearcher_1">AsyncSearcher(TSearch) Class</a><br /><a href="N_GSF_Searching">GSF.Searching Namespace</a><br />
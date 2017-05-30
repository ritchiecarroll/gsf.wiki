# AsyncSearcher(*TSearch*).UseRegex Property 
 

Gets or sets the flag that determines whether to process the search tokens as regular expressions.

**Namespace:**&nbsp;<a href="N_GSF_Searching">GSF.Searching</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseRegex { get; set; }
```

**VB**<br />
``` VB
Public Property UseRegex As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseRegex {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member UseRegex : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_UseRegex();
function set_UseRegex(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
This property supercedes the <a href="P_GSF_Searching_AsyncSearcher_1_UseWildcards">UseWildcards</a> property. In order to use wildcards, this property must be set to `false`.

## See Also


#### Reference
<a href="T_GSF_Searching_AsyncSearcher_1">AsyncSearcher(TSearch) Class</a><br /><a href="N_GSF_Searching">GSF.Searching Namespace</a><br />
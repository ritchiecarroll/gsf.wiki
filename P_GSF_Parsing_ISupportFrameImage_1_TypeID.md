# ISupportFrameImage(*TTypeIdentifier*).TypeID Property 
 

Gets the identifier that can be used for identifying the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
TTypeIdentifier TypeID { get; }
```

**VB**<br />
``` VB
ReadOnly Property TypeID As TTypeIdentifier
	Get
```

**C++**<br />
``` C++
property TTypeIdentifier TypeID {
	TTypeIdentifier get ();
}
```

**F#**<br />
``` F#
abstract TypeID : 'TTypeIdentifier with get

```

**JavaScript**<br />
``` JavaScript
function get_TypeID();

```


#### Property Value
Type: <a href="T_GSF_Parsing_ISupportFrameImage_1">*TTypeIdentifier*</a>

## Remarks

TypeID must be unique across all siblings implementing a common <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> or interface.

Output types implement this class so they have a consistently addressable identification property.


## See Also


#### Reference
<a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage(TTypeIdentifier) Interface</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
# Tag.GetTag Method 
 

Gets the tag identified by the given globally unique identifier.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF">GSF.PQDIF</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PQDIF_Tag">Tag</a> GetTag(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> id
)
```

**VB**<br />
``` VB
Public Shared Function GetTag ( 
	id As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="T_GSF_PQDIF_Tag">Tag</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PQDIF_Tag">Tag</a>^ GetTag(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> id
)
```

**F#**<br />
``` F#
static member GetTag : 
        id : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="T_GSF_PQDIF_Tag">Tag</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Tag.GetTag = function(id);
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The globally unique identifier for the tag to be retrieved.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PQDIF_Tag">Tag</a><br />The tag, if defined, or null if the tag is not found.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Tag">Tag Class</a><br /><a href="N_GSF_PQDIF">GSF.PQDIF Namespace</a><br />
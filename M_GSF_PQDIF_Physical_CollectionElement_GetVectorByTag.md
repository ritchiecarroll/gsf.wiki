# CollectionElement.GetVectorByTag Method 
 

Gets the element whose tag matches the one given as a parameter, type cast to <a href="T_GSF_PQDIF_Physical_VectorElement">VectorElement</a>.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_PQDIF_Physical_VectorElement">VectorElement</a> GetVectorByTag(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> tag
)
```

**VB**<br />
``` VB
Public Function GetVectorByTag ( 
	tag As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="T_GSF_PQDIF_Physical_VectorElement">VectorElement</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_PQDIF_Physical_VectorElement">VectorElement</a>^ GetVectorByTag(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> tag
)
```

**F#**<br />
``` F#
member GetVectorByTag : 
        tag : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="T_GSF_PQDIF_Physical_VectorElement">VectorElement</a> 

```

**JavaScript**<br />
``` JavaScript
function GetVectorByTag(tag);
```


#### Parameters
&nbsp;<dl><dt>tag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The tag to search by.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PQDIF_Physical_VectorElement">VectorElement</a><br />The element whose tag matches the one given, or null if no matching vector element exists.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />
# Tag.RefreshTags Method 
 

Refreshes the cache of tags used to return tags from the <a href="M_GSF_PQDIF_Tag_GetTag">GetTag(Guid)</a> method.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF">GSF.PQDIF</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void RefreshTags(
	<a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a> doc
)
```

**VB**<br />
``` VB
Public Shared Sub RefreshTags ( 
	doc As <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a>
)
```

**C++**<br />
``` C++
public:
static void RefreshTags(
	<a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a>^ doc
)
```

**F#**<br />
``` F#
static member RefreshTags : 
        doc : <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Tag.RefreshTags = function(doc);
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">System.Xml.Linq.XDocument</a><br />The XML document containing the tag definitions.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Tag">Tag Class</a><br /><a href="N_GSF_PQDIF">GSF.PQDIF Namespace</a><br />
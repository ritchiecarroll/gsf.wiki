# Tag.GenerateTags Method 
 

Generates a list of tags from the given XML document.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF">GSF.PQDIF</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_PQDIF_Tag">Tag</a>> GenerateTags(
	<a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a> doc
)
```

**VB**<br />
``` VB
Public Shared Function GenerateTags ( 
	doc As <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="T_GSF_PQDIF_Tag">Tag</a>)
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_PQDIF_Tag">Tag</a>^>^ GenerateTags(
	<a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a>^ doc
)
```

**F#**<br />
``` F#
static member GenerateTags : 
        doc : <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_PQDIF_Tag">Tag</a>> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Tag.GenerateTags = function(doc);
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">System.Xml.Linq.XDocument</a><br />The XML document containing the tag definitions.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(<a href="T_GSF_PQDIF_Tag">Tag</a>)<br />The list of tags as defined by the given XML document.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Tag">Tag Class</a><br /><a href="N_GSF_PQDIF">GSF.PQDIF Namespace</a><br />
# Identifier.GenerateIdentifiers Method 
 

Generates a list of identifiers valid for the given tag from the given XML document.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF">GSF.PQDIF</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_PQDIF_Identifier">Identifier</a>> GenerateIdentifiers(
	<a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a> doc,
	<a href="T_GSF_PQDIF_Tag">Tag</a> tag
)
```

**VB**<br />
``` VB
Public Shared Function GenerateIdentifiers ( 
	doc As <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a>,
	tag As <a href="T_GSF_PQDIF_Tag">Tag</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="T_GSF_PQDIF_Identifier">Identifier</a>)
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_PQDIF_Identifier">Identifier</a>^>^ GenerateIdentifiers(
	<a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a>^ doc, 
	<a href="T_GSF_PQDIF_Tag">Tag</a>^ tag
)
```

**F#**<br />
``` F#
static member GenerateIdentifiers : 
        doc : <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a> * 
        tag : <a href="T_GSF_PQDIF_Tag">Tag</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="T_GSF_PQDIF_Identifier">Identifier</a>> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Identifier.GenerateIdentifiers = function(doc, tag);
```


#### Parameters
&nbsp;<dl><dt>doc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">System.Xml.Linq.XDocument</a><br />The XML document containing tag definitions.</dd><dt>tag</dt><dd>Type: <a href="T_GSF_PQDIF_Tag">GSF.PQDIF.Tag</a><br />The tag for which valid identifier values are to be generated.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(<a href="T_GSF_PQDIF_Identifier">Identifier</a>)<br />The list of identifiers valid for the given tag.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Identifier">Identifier Class</a><br /><a href="N_GSF_PQDIF">GSF.PQDIF Namespace</a><br />
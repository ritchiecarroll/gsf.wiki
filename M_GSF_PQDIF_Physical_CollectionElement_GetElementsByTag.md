# CollectionElement.GetElementsByTag Method 
 

Gets the elements whose tag matches the one given as a parameter.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_PQDIF_Physical_Element">Element</a>> GetElementsByTag(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> tag
)
```

**VB**<br />
``` VB
Public Function GetElementsByTag ( 
	tag As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_PQDIF_Physical_Element">Element</a>)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_PQDIF_Physical_Element">Element</a>^>^ GetElementsByTag(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> tag
)
```

**F#**<br />
``` F#
member GetElementsByTag : 
        tag : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_PQDIF_Physical_Element">Element</a>> 

```

**JavaScript**<br />
``` JavaScript
function GetElementsByTag(tag);
```


#### Parameters
&nbsp;<dl><dt>tag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The tag of the elements to be retrieved.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_PQDIF_Physical_Element">Element</a>)<br />An <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> of <a href="T_GSF_PQDIF_Physical_Element">Element</a>s identified by the given *tag*.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />
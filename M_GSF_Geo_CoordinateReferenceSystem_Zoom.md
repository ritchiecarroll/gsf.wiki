# CoordinateReferenceSystem.Zoom Method 
 

Returns the zoom level corresponding to the given scale factor.

**Namespace:**&nbsp;<a href="N_GSF_Geo">GSF.Geo</a><br />**Assembly:**&nbsp;GSF.Geo (in GSF.Geo.dll) Version: 2.2.58.0 (2.2.58.0)

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Zoom(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> scale
)
```

**VB**<br />
``` VB
Public Overridable Function Zoom ( 
	scale As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Zoom(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> scale
)
```

**F#**<br />
``` F#
abstract Zoom : 
        scale : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
override Zoom : 
        scale : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
```

**JavaScript**<br />
``` JavaScript
function Zoom(scale);
```


#### Parameters
&nbsp;<dl><dt>scale</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The scale factor.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The zoom level corresponding to the given scale factor.

## See Also


#### Reference
<a href="T_GSF_Geo_CoordinateReferenceSystem">CoordinateReferenceSystem Class</a><br /><a href="N_GSF_Geo">GSF.Geo Namespace</a><br />
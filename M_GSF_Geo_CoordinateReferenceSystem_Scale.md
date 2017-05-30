# CoordinateReferenceSystem.Scale Method 
 

Returns the scale used when transforming projected coordinates into pixel coordinates for a particular zoom. For example, it returns `256 * 2^zoom` for Mercator-based CRS.

**Namespace:**&nbsp;<a href="N_GSF_Geo">GSF.Geo</a><br />**Assembly:**&nbsp;GSF.Geo (in GSF.Geo.dll) Version: 2.2.58.0 (2.2.58.0)

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Scale(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> zoom
)
```

**VB**<br />
``` VB
Public Overridable Function Scale ( 
	zoom As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Scale(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> zoom
)
```

**F#**<br />
``` F#
abstract Scale : 
        zoom : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
override Scale : 
        zoom : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
```

**JavaScript**<br />
``` JavaScript
function Scale(zoom);
```


#### Parameters
&nbsp;<dl><dt>zoom</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The zoom level.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The scale at the given zoom level.

## See Also


#### Reference
<a href="T_GSF_Geo_CoordinateReferenceSystem">CoordinateReferenceSystem Class</a><br /><a href="N_GSF_Geo">GSF.Geo Namespace</a><br />
# CoordinateReferenceSystem.Translate Method (Point, Double)
 

Translates the given cartesian point to a geographical coordinate at the given zoom level.

**Namespace:**&nbsp;<a href="N_GSF_Geo">GSF.Geo</a><br />**Assembly:**&nbsp;GSF.Geo (in GSF.Geo.dll) Version: 2.2.58.0 (2.2.58.0)

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> Translate(
	<a href="T_GSF_Drawing_Point">Point</a> point,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> zoom
)
```

**VB**<br />
``` VB
Public Overridable Function Translate ( 
	point As <a href="T_GSF_Drawing_Point">Point</a>,
	zoom As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>^ Translate(
	<a href="T_GSF_Drawing_Point">Point</a>^ point, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> zoom
)
```

**F#**<br />
``` F#
abstract Translate : 
        point : <a href="T_GSF_Drawing_Point">Point</a> * 
        zoom : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> 
override Translate : 
        point : <a href="T_GSF_Drawing_Point">Point</a> * 
        zoom : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> 
```

**JavaScript**<br />
``` JavaScript
function Translate(point, zoom);
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_GSF_Drawing_Point">GSF.Drawing.Point</a><br />The point to be translated.</dd><dt>zoom</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The zoom level.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a><br />The geographical location of the point.

## See Also


#### Reference
<a href="T_GSF_Geo_CoordinateReferenceSystem">CoordinateReferenceSystem Class</a><br /><a href="Overload_GSF_Geo_CoordinateReferenceSystem_Translate">Translate Overload</a><br /><a href="N_GSF_Geo">GSF.Geo Namespace</a><br />
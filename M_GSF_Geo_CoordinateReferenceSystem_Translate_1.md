# CoordinateReferenceSystem.Translate Method (GeoCoordinate, Double)
 

Translates the given geographical coordinate to a cartesian point at the given zoom level.

**Namespace:**&nbsp;<a href="N_GSF_Geo">GSF.Geo</a><br />**Assembly:**&nbsp;GSF.Geo (in GSF.Geo.dll) Version: 2.2.58.0 (2.2.58.0)

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_Drawing_Point">Point</a> Translate(
	<a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> coordinate,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> zoom
)
```

**VB**<br />
``` VB
Public Overridable Function Translate ( 
	coordinate As <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>,
	zoom As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="T_GSF_Drawing_Point">Point</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_Drawing_Point">Point</a>^ Translate(
	<a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>^ coordinate, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> zoom
)
```

**F#**<br />
``` F#
abstract Translate : 
        coordinate : <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> * 
        zoom : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="T_GSF_Drawing_Point">Point</a> 
override Translate : 
        coordinate : <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> * 
        zoom : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="T_GSF_Drawing_Point">Point</a> 
```

**JavaScript**<br />
``` JavaScript
function Translate(coordinate, zoom);
```


#### Parameters
&nbsp;<dl><dt>coordinate</dt><dd>Type: <a href="T_GSF_Geo_GeoCoordinate">GSF.Geo.GeoCoordinate</a><br />The coordinate to be translated.</dd><dt>zoom</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The zoom level.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Drawing_Point">Point</a><br />The cartesian point corresponding to the given coordinate.

## See Also


#### Reference
<a href="T_GSF_Geo_CoordinateReferenceSystem">CoordinateReferenceSystem Class</a><br /><a href="Overload_GSF_Geo_CoordinateReferenceSystem_Translate">Translate Overload</a><br /><a href="N_GSF_Geo">GSF.Geo Namespace</a><br />
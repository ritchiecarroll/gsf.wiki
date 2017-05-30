# SphericalMercator.Unproject Method 
 

Unprojects the given point to the geographical coordinate system.

**Namespace:**&nbsp;<a href="N_GSF_Geo">GSF.Geo</a><br />**Assembly:**&nbsp;GSF.Geo (in GSF.Geo.dll) Version: 2.2.58.0 (2.2.58.0)

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> Unproject(
	<a href="T_GSF_Drawing_Point">Point</a> point
)
```

**VB**<br />
``` VB
Public Function Unproject ( 
	point As <a href="T_GSF_Drawing_Point">Point</a>
) As <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>^ Unproject(
	<a href="T_GSF_Drawing_Point">Point</a>^ point
) sealed
```

**F#**<br />
``` F#
abstract Unproject : 
        point : <a href="T_GSF_Drawing_Point">Point</a> -> <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> 
override Unproject : 
        point : <a href="T_GSF_Drawing_Point">Point</a> -> <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> 
```

**JavaScript**<br />
``` JavaScript
function Unproject(point);
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_GSF_Drawing_Point">GSF.Drawing.Point</a><br />The point to be unprojected.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a><br />The geographical coordinates of the given point.

#### Implements
<a href="M_GSF_Geo_IProjection_Unproject">IProjection.Unproject(Point)</a><br />

## See Also


#### Reference
<a href="T_GSF_Geo_SphericalMercator">SphericalMercator Class</a><br /><a href="N_GSF_Geo">GSF.Geo Namespace</a><br />
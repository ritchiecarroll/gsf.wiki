# SphericalMercator.Project Method 
 

Projects the given coordinates onto the xy-coordinate system.

**Namespace:**&nbsp;<a href="N_GSF_Geo">GSF.Geo</a><br />**Assembly:**&nbsp;GSF.Geo (in GSF.Geo.dll) Version: 2.2.58.0 (2.2.58.0)

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Drawing_Point">Point</a> Project(
	<a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> coordinate
)
```

**VB**<br />
``` VB
Public Function Project ( 
	coordinate As <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>
) As <a href="T_GSF_Drawing_Point">Point</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_Drawing_Point">Point</a>^ Project(
	<a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>^ coordinate
) sealed
```

**F#**<br />
``` F#
abstract Project : 
        coordinate : <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> -> <a href="T_GSF_Drawing_Point">Point</a> 
override Project : 
        coordinate : <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> -> <a href="T_GSF_Drawing_Point">Point</a> 
```

**JavaScript**<br />
``` JavaScript
function Project(coordinate);
```


#### Parameters
&nbsp;<dl><dt>coordinate</dt><dd>Type: <a href="T_GSF_Geo_GeoCoordinate">GSF.Geo.GeoCoordinate</a><br />The geographical coordinates to be projected.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Drawing_Point">Point</a><br />The given coordinates projected onto the xy-coordinate system.

#### Implements
<a href="M_GSF_Geo_IProjection_Project">IProjection.Project(GeoCoordinate)</a><br />

## See Also


#### Reference
<a href="T_GSF_Geo_SphericalMercator">SphericalMercator Class</a><br /><a href="N_GSF_Geo">GSF.Geo Namespace</a><br />
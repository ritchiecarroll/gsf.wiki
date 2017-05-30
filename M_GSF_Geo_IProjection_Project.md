# IProjection.Project Method 
 

Projects the given coordinates onto the xy-coordinate system.

**Namespace:**&nbsp;<a href="N_GSF_Geo">GSF.Geo</a><br />**Assembly:**&nbsp;GSF.Geo (in GSF.Geo.dll) Version: 2.2.58.0 (2.2.58.0)

## Syntax

**C#**<br />
``` C#
<a href="T_GSF_Drawing_Point">Point</a> Project(
	<a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> coordinate
)
```

**VB**<br />
``` VB
Function Project ( 
	coordinate As <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>
) As <a href="T_GSF_Drawing_Point">Point</a>
```

**C++**<br />
``` C++
<a href="T_GSF_Drawing_Point">Point</a>^ Project(
	<a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>^ coordinate
)
```

**F#**<br />
``` F#
abstract Project : 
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

## See Also


#### Reference
<a href="T_GSF_Geo_IProjection">IProjection Interface</a><br /><a href="N_GSF_Geo">GSF.Geo Namespace</a><br />
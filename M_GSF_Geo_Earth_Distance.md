# Earth.Distance Method 
 

Returns the distance, in meters, between two geographical coordinates.

**Namespace:**&nbsp;<a href="N_GSF_Geo">GSF.Geo</a><br />**Assembly:**&nbsp;GSF.Geo (in GSF.Geo.dll) Version: 2.2.58.0 (2.2.58.0)

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Distance(
	<a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> coordinate1,
	<a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> coordinate2
)
```

**VB**<br />
``` VB
Public Overrides Function Distance ( 
	coordinate1 As <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>,
	coordinate2 As <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Distance(
	<a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>^ coordinate1, 
	<a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a>^ coordinate2
) override
```

**F#**<br />
``` F#
abstract Distance : 
        coordinate1 : <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> * 
        coordinate2 : <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
override Distance : 
        coordinate1 : <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> * 
        coordinate2 : <a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
```

**JavaScript**<br />
``` JavaScript
function Distance(coordinate1, coordinate2);
```


#### Parameters
&nbsp;<dl><dt>coordinate1</dt><dd>Type: <a href="T_GSF_Geo_GeoCoordinate">GSF.Geo.GeoCoordinate</a><br />The first geographical coordinate.</dd><dt>coordinate2</dt><dd>Type: <a href="T_GSF_Geo_GeoCoordinate">GSF.Geo.GeoCoordinate</a><br />The second geographical coordinate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The distance between two geographical coordinates.

## See Also


#### Reference
<a href="T_GSF_Geo_Earth">Earth Class</a><br /><a href="N_GSF_Geo">GSF.Geo Namespace</a><br />
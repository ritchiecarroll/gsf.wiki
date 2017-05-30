# GSF.Geo Namespace
 

\[Missing <summary> documentation for "N:GSF.Geo"\]


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Geo_CoordinateReferenceSystem">CoordinateReferenceSystem</a></td><td>
Abstract class that defines coordinate reference systems for projecting geographical points into pixel (screen) coordinates and back.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Geo_Earth">Earth</a></td><td>
Serves as the base for CRS that are global such that they cover the earth.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Geo_EPSG3857">EPSG3857</a></td><td>
The most common CRS for online maps. Uses Spherical Mercator projection.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Geo_GeoCoordinate">GeoCoordinate</a></td><td>
Represents a location in the geographical coordinate system.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Geo_SphericalMercator">SphericalMercator</a></td><td>
Spherical Mercator projection; the most common projection for online maps. Assumes that Earth is a sphere. Used by the `EPSG:3857` CRS.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Geo_Transformation">Transformation</a></td><td>
Represents a linear transformation over an xy-coordinate system.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Geo_IProjection">IProjection</a></td><td>
Defines a map projection to translate geographical coordinates to points in an xy-coordinate system.</td></tr></table>&nbsp;

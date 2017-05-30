# EPSG3857 Class
 

The most common CRS for online maps. Uses Spherical Mercator projection.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Geo_CoordinateReferenceSystem">GSF.Geo.CoordinateReferenceSystem</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Geo_Earth">GSF.Geo.Earth</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Geo.EPSG3857<br />
**Namespace:**&nbsp;<a href="N_GSF_Geo">GSF.Geo</a><br />**Assembly:**&nbsp;GSF.Geo (in GSF.Geo.dll) Version: 2.2.58.0 (2.2.58.0)

## Syntax

**C#**<br />
``` C#
public class EPSG3857 : <a href="T_GSF_Geo_Earth">Earth</a>
```

**VB**<br />
``` VB
Public Class EPSG3857
	Inherits <a href="T_GSF_Geo_Earth">Earth</a>
```

**C++**<br />
``` C++
public ref class EPSG3857 : public <a href="T_GSF_Geo_Earth">Earth</a>
```

**F#**<br />
``` F#
type EPSG3857 =  
    class
        inherit <a href="T_GSF_Geo_Earth">Earth</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Geo.EPSG3857 = function();

Type.createClass(
	'GSF.Geo.EPSG3857',
	<a href="T_GSF_Geo_Earth">GSF.Geo.Earth</a>);
```

The EPSG3857 type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Geo_EPSG3857__ctor">EPSG3857</a></td><td>
Creates a new instance of the EPSG3857 class.</td></tr></table>&nbsp;
<a href="#epsg3857-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Geo_EPSG3857_Projection">Projection</a></td><td>
Gets the projection used by the CRS.
 (Overrides <a href="P_GSF_Geo_CoordinateReferenceSystem_Projection">CoordinateReferenceSystem.Projection</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Geo_EPSG3857_Transformation">Transformation</a></td><td>
Gets the transformation used by the CRS.
 (Overrides <a href="P_GSF_Geo_CoordinateReferenceSystem_Transformation">CoordinateReferenceSystem.Transformation</a>.)</td></tr></table>&nbsp;
<a href="#epsg3857-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Geo_Earth_Distance">Distance</a></td><td>
Returns the distance, in meters, between two geographical coordinates.
 (Inherited from <a href="T_GSF_Geo_Earth">Earth</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Geo_CoordinateReferenceSystem_Scale">Scale</a></td><td>
Returns the scale used when transforming projected coordinates into pixel coordinates for a particular zoom. For example, it returns `256 * 2^zoom` for Mercator-based CRS.
 (Inherited from <a href="T_GSF_Geo_CoordinateReferenceSystem">CoordinateReferenceSystem</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Geo_CoordinateReferenceSystem_Translate_1">Translate(GeoCoordinate, Double)</a></td><td>
Translates the given geographical coordinate to a cartesian point at the given zoom level.
 (Inherited from <a href="T_GSF_Geo_CoordinateReferenceSystem">CoordinateReferenceSystem</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Geo_CoordinateReferenceSystem_Translate">Translate(Point, Double)</a></td><td>
Translates the given cartesian point to a geographical coordinate at the given zoom level.
 (Inherited from <a href="T_GSF_Geo_CoordinateReferenceSystem">CoordinateReferenceSystem</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Geo_CoordinateReferenceSystem_Zoom">Zoom</a></td><td>
Returns the zoom level corresponding to the given scale factor.
 (Inherited from <a href="T_GSF_Geo_CoordinateReferenceSystem">CoordinateReferenceSystem</a>.)</td></tr></table>&nbsp;
<a href="#epsg3857-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#epsg3857-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Geo">GSF.Geo Namespace</a><br />
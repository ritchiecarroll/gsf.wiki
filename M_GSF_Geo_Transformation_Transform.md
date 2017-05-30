# Transformation.Transform Method 
 

Transforms the given point to another location.

**Namespace:**&nbsp;<a href="N_GSF_Geo">GSF.Geo</a><br />**Assembly:**&nbsp;GSF.Geo (in GSF.Geo.dll) Version: 2.2.58.0 (2.2.58.0)

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Drawing_Point">Point</a> Transform(
	<a href="T_GSF_Drawing_Point">Point</a> point,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> scale = 1
)
```

**VB**<br />
``` VB
Public Function Transform ( 
	point As <a href="T_GSF_Drawing_Point">Point</a>,
	Optional scale As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 1
) As <a href="T_GSF_Drawing_Point">Point</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Drawing_Point">Point</a>^ Transform(
	<a href="T_GSF_Drawing_Point">Point</a>^ point, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> scale = 1
)
```

**F#**<br />
``` F#
member Transform : 
        point : <a href="T_GSF_Drawing_Point">Point</a> * 
        ?scale : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
(* Defaults:
        let _scale = defaultArg scale 1
*)
-> <a href="T_GSF_Drawing_Point">Point</a> 

```

**JavaScript**<br />
``` JavaScript
function Transform(point, scale);
```


#### Parameters
&nbsp;<dl><dt>point</dt><dd>Type: <a href="T_GSF_Drawing_Point">GSF.Drawing.Point</a><br />The point to be transformed.</dd><dt>scale (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The scale to apply after the transformation.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Drawing_Point">Point</a><br />The transformed point.

## See Also


#### Reference
<a href="T_GSF_Geo_Transformation">Transformation Class</a><br /><a href="N_GSF_Geo">GSF.Geo Namespace</a><br />
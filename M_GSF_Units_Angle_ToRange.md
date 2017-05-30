# Angle.ToRange Method 
 

Gets the equivalent angle moved within the range of *minValue* and *minValue* + 2.0 * <a href="http://msdn2.microsoft.com/en-us/library/57db8sxw" target="_blank">PI</a>.

**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Units_Angle">Angle</a> ToRange(
	<a href="T_GSF_Units_Angle">Angle</a> minValue,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> inclusive = true
)
```

**VB**<br />
``` VB
Public Function ToRange ( 
	minValue As <a href="T_GSF_Units_Angle">Angle</a>,
	Optional inclusive As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="T_GSF_Units_Angle">Angle</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Units_Angle">Angle</a> ToRange(
	<a href="T_GSF_Units_Angle">Angle</a> minValue, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> inclusive = true
)
```

**F#**<br />
``` F#
member ToRange : 
        minValue : <a href="T_GSF_Units_Angle">Angle</a> * 
        ?inclusive : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _inclusive = defaultArg inclusive true
*)
-> <a href="T_GSF_Units_Angle">Angle</a> 

```

**JavaScript**<br />
``` JavaScript
function ToRange(minValue, inclusive);
```


#### Parameters
&nbsp;<dl><dt>minValue</dt><dd>Type: <a href="T_GSF_Units_Angle">GSF.Units.Angle</a><br />The minimum value of the range.</dd><dt>inclusive (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Indicates whether the range is inclusive of the minimum value.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Units_Angle">Angle</a><br />The equivalent angle within the specified range.

## See Also


#### Reference
<a href="T_GSF_Units_Angle">Angle Structure</a><br /><a href="N_GSF_Units">GSF.Units Namespace</a><br />
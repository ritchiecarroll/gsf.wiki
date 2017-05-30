# SI2 Class
 

Defines constant factors based on 1024 for related binary SI units of measure used in computational measurements.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Units.SI2<br />
**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class SI2
```

**VB**<br />
``` VB
Public NotInheritable Class SI2
```

**C++**<br />
``` C++
public ref class SI2 abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type SI2 =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Units.SI2 = function();

Type.createClass(
	'GSF.Units.SI2');
```

The SI2 type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Units_SI2_Factors">Factors</a></td><td>
Gets an array of all the defined binary SI unit factors ordered from least (<a href="F_GSF_Units_SI2_Kilo">Kilo</a>) to greatest (<a href="F_GSF_Units_SI2_Exa">Exa</a>).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Units_SI2_IECNames">IECNames</a></td><td>
Gets an array of all the defined IEC binary unit factor SI names ordered from least (<a href="F_GSF_Units_SI2_Kibi">Kibi</a>) to greatest (<a href="F_GSF_Units_SI2_Exbi">Exbi</a>).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Units_SI2_IECSymbols">IECSymbols</a></td><td>
Gets an array of all the defined IEC binary unit factor SI prefix symbols ordered from least (<a href="F_GSF_Units_SI2_Kibi">Kibi</a>) to greatest (<a href="F_GSF_Units_SI2_Exbi">Exbi</a>).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Units_SI2_Names">Names</a></td><td>
Gets an array of all the defined common binary unit factor SI names ordered from least (<a href="F_GSF_Units_SI2_Kilo">Kilo</a>) to greatest (<a href="F_GSF_Units_SI2_Exa">Exa</a>).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Units_SI2_Symbols">Symbols</a></td><td>
Gets an array of all the defined common binary unit factor SI prefix symbols ordered from least (<a href="F_GSF_Units_SI2_Kilo">Kilo</a>) to greatest (<a href="F_GSF_Units_SI2_Exa">Exa</a>).</td></tr></table>&nbsp;
<a href="#si2-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_SI2_ToScaledString_1">ToScaledString(Int64, String, String, Int64, Int64)</a></td><td>
Turns the given number of units (e.g., bytes) into a textual representation with an appropriate unit scaling and common named representation (e.g., KB, MB, GB, TB, etc.).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_SI2_ToScaledString_3">ToScaledString(Int64, String, String[], Int64, Int64)</a></td><td>
Turns the given number of units (e.g., bytes) into a textual representation with an appropriate unit scaling and common named representation (e.g., KB, MB, GB, TB, etc.).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_SI2_ToScaledString">ToScaledString(Int64, Int32, String, String[], Int64, Int64)</a></td><td>
Turns the given number of units (e.g., bytes) into a textual representation with an appropriate unit scaling and common named representation (e.g., KB, MB, GB, TB, etc.).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_SI2_ToScaledString_2">ToScaledString(Int64, String, String, String[], Int32, Int64, Int64)</a></td><td>
Turns the given number of units (e.g., bytes) into a textual representation with an appropriate unit scaling given string array of factor names or symbols.</td></tr></table>&nbsp;
<a href="#si2-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI2_Exa">Exa</a></td><td>
1 exa, binary (E) = 1,152,921,504,606,846,976</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI2_Exbi">Exbi</a></td><td>
1 exbi (Ei) = 1,152,921,504,606,846,976</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI2_Gibi">Gibi</a></td><td>
1 gibi (Gi) = 1,073,741,824</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI2_Giga">Giga</a></td><td>
1 giga, binary (G) = 1,073,741,824</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI2_Kibi">Kibi</a></td><td>
1 kibi (Ki) = 1,024</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI2_Kilo">Kilo</a></td><td>
1 kilo, binary (K) = 1,024</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI2_Mebi">Mebi</a></td><td>
1 mebi (Mi) = 1,048,576</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI2_Mega">Mega</a></td><td>
1 mega, binary (M) = 1,048,576</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI2_Pebi">Pebi</a></td><td>
1 pebi (Pi) = 1,125,899,906,842,624</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI2_Peta">Peta</a></td><td>
1 peta, binary (P) = 1,125,899,906,842,624</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI2_Tebi">Tebi</a></td><td>
1 tebi (Ti) = 1,099,511,627,776</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI2_Tera">Tera</a></td><td>
1 tera, binary (T) = 1,099,511,627,776</td></tr></table>&nbsp;
<a href="#si2-class">Back to Top</a>

## Remarks
See <a href="http://physics.nist.gov/cuu/Units/binary.html">NIST Reference</a> for information on IEC standard names.

## See Also


#### Reference
<a href="N_GSF_Units">GSF.Units Namespace</a><br />
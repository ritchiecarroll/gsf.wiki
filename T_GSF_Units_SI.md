# SI Class
 

Defines constant factors for SI units of measure to handle metric conversions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Units.SI<br />
**Namespace:**&nbsp;<a href="N_GSF_Units">GSF.Units</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class SI
```

**VB**<br />
``` VB
Public NotInheritable Class SI
```

**C++**<br />
``` C++
public ref class SI abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type SI =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Units.SI = function();

Type.createClass(
	'GSF.Units.SI');
```

The SI type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Units_SI_Factors">Factors</a></td><td>
Gets an array of all the defined SI unit factors ordered from least (<a href="F_GSF_Units_SI_Yocto">Yocto</a>) to greatest (<a href="F_GSF_Units_SI_Yotta">Yotta</a>).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Units_SI_Names">Names</a></td><td>
Gets an array of all the defined unit factor SI names ordered from least (<a href="F_GSF_Units_SI_Yocto">Yocto</a>) to greatest (<a href="F_GSF_Units_SI_Yotta">Yotta</a>).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Units_SI_Symbols">Symbols</a></td><td>
Gets an array of all the defined unit factor SI prefix symbols ordered from least (<a href="F_GSF_Units_SI_Yocto">Yocto</a>) to greatest (<a href="F_GSF_Units_SI_Yotta">Yotta</a>).</td></tr></table>&nbsp;
<a href="#si-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_SI_ToScaledString_1">ToScaledString(Double, String, String, Double, Double)</a></td><td>
Turns the given number of units into a textual representation with an appropriate unit scaling.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_SI_ToScaledString_3">ToScaledString(Double, String, String[], Double, Double)</a></td><td>
Turns the given number of units into a textual representation with an appropriate unit scaling.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_SI_ToScaledString">ToScaledString(Double, Int32, String, String[], Double, Double)</a></td><td>
Turns the given number of units into a textual representation with an appropriate unit scaling.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_SI_ToScaledString_2">ToScaledString(Double, String, String, String[], Int32, Double, Double)</a></td><td>
Turns the given number of units into a textual representation with an appropriate unit scaling given string array of factor names or symbols.</td></tr></table>&nbsp;
<a href="#si-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Atto">Atto</a></td><td>
SI prefix a, 10^-18</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Centi">Centi</a></td><td>
SI prefix c, 10^-2</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Deca">Deca</a></td><td>
SI prefix da, 10^1</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Deci">Deci</a></td><td>
SI prefix d, 10^-1</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Exa">Exa</a></td><td>
SI prefix E, 10^18</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Femto">Femto</a></td><td>
SI prefix f, 10^-15</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Giga">Giga</a></td><td>
SI prefix G, 10^9</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Hecto">Hecto</a></td><td>
SI prefix h, 10^2</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Kilo">Kilo</a></td><td>
SI prefix k, 10^3</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Mega">Mega</a></td><td>
SI prefix M, 10^6</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Micro">Micro</a></td><td>
SI prefix µ, 10^-6</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Milli">Milli</a></td><td>
SI prefix m, 10^-3</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Nano">Nano</a></td><td>
SI prefix n, 10^-9</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Peta">Peta</a></td><td>
SI prefix P, 10^15</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Pico">Pico</a></td><td>
SI prefix p, 10^-12</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Tera">Tera</a></td><td>
SI prefix T, 10^12</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Yocto">Yocto</a></td><td>
SI prefix y, 10^-24</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Yotta">Yotta</a></td><td>
SI prefix Y, 10^24</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Zepto">Zepto</a></td><td>
SI prefix z, 10^-21</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Units_SI_Zetta">Zetta</a></td><td>
SI prefix Z, 10^21</td></tr></table>&nbsp;
<a href="#si-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Units">GSF.Units Namespace</a><br />
# Phasor Structure
 

Represents a phasor as a complex number value and a type (i.e., a voltage or a current).

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public struct Phasor : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Phasor>
```

**VB**<br />
``` VB
Public Structure Phasor
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of Phasor)
```

**C++**<br />
``` C++
public value class Phasor : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Phasor>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type Phasor =  
    struct
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Phasor>
    end
```

**JavaScript**<br />
``` JavaScript

```

The Phasor type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_Phasor__ctor">Phasor(PhasorType, ComplexNumber)</a></td><td>
Creates a Phasor of the specified *type* from the given <a href="T_GSF_ComplexNumber">ComplexNumber</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_Phasor__ctor_1">Phasor(PhasorType, Angle, Double)</a></td><td>
Creates a Phasor of the specified *type* from the given polar values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_Phasor__ctor_2">Phasor(PhasorType, Double, Double)</a></td><td>
Creates a Phasor of the specified *type* from the given rectangular values.</td></tr></table>&nbsp;
<a href="#phasor-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Units_EE_Phasor_Conjugate">Conjugate</a></td><td>
Gets the complex conjugate of this Phasor.</td></tr></table>&nbsp;
<a href="#phasor-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_CalculateActivePower">CalculateActivePower</a></td><td>
Calculates active (or real) power P, i.e., total watts, from imaginary and real components of a voltage and current phasor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_CalculateApparentPower">CalculateApparentPower</a></td><td>
Calculates apparent power |S|, i.e., magnitude of complex power, from a voltage and current phasor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_CalculateComplexPower">CalculateComplexPower</a></td><td>
Calculates complex power S, i.e., total volt-amperes power vector, from a voltage and current phasor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_CalculateReactivePower">CalculateReactivePower</a></td><td>
Calculates reactive power Q, i.e., total volt-amperes of reactive power, from imaginary and real components of a voltage and current phasor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_CalculateRelativePhase">CalculateRelativePhase</a></td><td>
Calculates phase φ of voltage relative to current, i.e., angle difference between current and voltage phasor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_Phasor_Equals_1">Equals(Object)</a></td><td>
Returns a value indicating whether this instance is equal to a specified object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_Phasor_Equals">Equals(Phasor)</a></td><td>
Returns a value indicating whether this instance is equal to a specified Phasor value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_Phasor_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_Pow">Pow</a></td><td>
Returns specified Phasor raised to the specified power.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Units_EE_Phasor_ToString">ToString</a></td><td>
Converts the numeric value of this instance to its equivalent string representation.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#phasor-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_op_Addition">Addition</a></td><td>
Returns computed sum of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_op_Division">Division</a></td><td>
Returns computed division of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_op_Equality">Equality</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_op_Exponent">Exponent</a></td><td>
Returns result of first value raised to power of second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_op_Implicit">Implicit(Phasor to ComplexNumber)</a></td><td>
Implicitly converts a Phasor to a <a href="T_GSF_ComplexNumber">ComplexNumber</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_op_Implicit_1">Implicit(Phasor to Complex)</a></td><td>
Implicitly converts a Phasor to a .NET <a href="http://msdn2.microsoft.com/en-us/library/ee259523" target="_blank">Complex</a> value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_op_Inequality">Inequality</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_op_Multiply">Multiply</a></td><td>
Returns computed product of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_op_Subtraction">Subtraction</a></td><td>
Returns computed difference of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Units_EE_Phasor_op_UnaryNegation">UnaryNegation</a></td><td>
Returns the negated value.</td></tr></table>&nbsp;
<a href="#phasor-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Units_EE_Phasor_Type">Type</a></td><td>
Phasor type.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Units_EE_Phasor_Value">Value</a></td><td>
Phasor value.</td></tr></table>&nbsp;
<a href="#phasor-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#phasor-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />
# ComplexNumber Structure
 

Represents a complex number.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public struct ComplexNumber : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><ComplexNumber>
```

**VB**<br />
``` VB
Public Structure ComplexNumber
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of ComplexNumber)
```

**C++**<br />
``` C++
public value class ComplexNumber : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><ComplexNumber>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type ComplexNumber =  
    struct
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><ComplexNumber>
    end
```

**JavaScript**<br />
``` JavaScript

```

The ComplexNumber type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComplexNumber__ctor">ComplexNumber(ComplexNumber)</a></td><td>
Creates a ComplexNumber from the given ComplexNumber.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComplexNumber__ctor_2">ComplexNumber(Double, Double)</a></td><td>
Creates a ComplexNumber from the given rectangular values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComplexNumber__ctor_1">ComplexNumber(Angle, Double)</a></td><td>
Creates a ComplexNumber from the given polar values.</td></tr></table>&nbsp;
<a href="#complexnumber-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComplexNumber_AllAssigned">AllAssigned</a></td><td>
Gets a boolean value indicating if each composite value of the ComplexNumber (i.e., real and imaginary) has been assigned a value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComplexNumber_Angle">Angle</a></td><td>
Gets or sets the <a href="P_GSF_ComplexNumber_Angle">Angle</a> (a.k.a. the argument) in radians of this ComplexNumber.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComplexNumber_Conjugate">Conjugate</a></td><td>
Gets the complex conjugate of this ComplexNumber.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComplexNumber_Imaginary">Imaginary</a></td><td>
Gets or sets the imaginary component of this ComplexNumber.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComplexNumber_Magnitude">Magnitude</a></td><td>
Gets or sets the magnitude (a.k.a. the modulus or absolute value) of this ComplexNumber.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComplexNumber_NoneAssigned">NoneAssigned</a></td><td>
Gets a boolean value indicating if each composite value of the ComplexNumber (i.e., real and imaginary) has not been assigned a value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ComplexNumber_Real">Real</a></td><td>
Gets or sets the real component of this ComplexNumber.</td></tr></table>&nbsp;
<a href="#complexnumber-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComplexNumber_Equals_1">Equals(Object)</a></td><td>
Returns a value indicating whether this instance is equal to a specified object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComplexNumber_Equals">Equals(ComplexNumber)</a></td><td>
Returns a value indicating whether this instance is equal to a specified ComplexNumber value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComplexNumber_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_Parse">Parse</a></td><td>
Converts the string representation of a complex number to its complex number equivalent.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_Pow">Pow</a></td><td>
Returns specified ComplexNumber raised to the specified power.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ComplexNumber_ToString">ToString</a></td><td>
Converts the numeric value of this instance to its equivalent string representation.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#complexnumber-structure">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_op_Addition">Addition</a></td><td>
Returns computed sum of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_op_Division">Division</a></td><td>
Returns computed division of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_op_Equality">Equality</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_op_Exponent">Exponent</a></td><td>
Returns result of first value raised to power of second value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_op_Implicit_1">Implicit(Double to ComplexNumber)</a></td><td>
Implicitly converts a <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> to a ComplexNumber.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_op_Implicit_2">Implicit(Complex to ComplexNumber)</a></td><td>
Implicitly converts a .NET <a href="http://msdn2.microsoft.com/en-us/library/ee259523" target="_blank">Complex</a> value to a ComplexNumber.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_op_Implicit">Implicit(ComplexNumber to Complex)</a></td><td>
Implicitly converts a ComplexNumber to a .NET <a href="http://msdn2.microsoft.com/en-us/library/ee259523" target="_blank">Complex</a> value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_op_Inequality">Inequality</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_op_Multiply">Multiply</a></td><td>
Returns computed product of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_op_Subtraction">Subtraction</a></td><td>
Returns computed difference of values.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ComplexNumber_op_UnaryNegation">UnaryNegation</a></td><td>
Returns the negated value.</td></tr></table>&nbsp;
<a href="#complexnumber-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#complexnumber-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />
# Random Class
 

Generates cryptographically strong random numbers.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Security.Cryptography.Random<br />
**Namespace:**&nbsp;<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Random
```

**VB**<br />
``` VB
Public NotInheritable Class Random
```

**C++**<br />
``` C++
public ref class Random abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Random =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Security.Cryptography.Random = function();

Type.createClass(
	'GSF.Security.Cryptography.Random');
```

The Random type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Random_Boolean">Boolean</a></td><td>
Generates a cryptographically strong random boolean (i.e., a coin toss).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Random_Byte">Byte</a></td><td>
Generates a cryptographically strong 8-bit random integer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Random_Decimal">Decimal</a></td><td>
Generates a semi cryptographically strong random decimal between zero and one. i.e. [0-1)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Random_Int16">Int16</a></td><td>
Generates a cryptographically strong 16-bit random integer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Random_Int24">Int24</a></td><td>
Generates a cryptographically strong 24-bit random integer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Random_Int32">Int32</a></td><td>
Generates a cryptographically strong 32-bit random integer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Random_Int64">Int64</a></td><td>
Generates a cryptographically strong 64-bit random integer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Random_Number">Number</a></td><td>
Generates a semi cryptographically strong double-precision floating-point random number between zero and one. i.e. [0-1)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Random_UInt16">UInt16</a></td><td>
Generates a cryptographically strong unsigned 16-bit random integer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Random_UInt24">UInt24</a></td><td>
Generates a cryptographically strong unsigned 24-bit random integer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Random_UInt32">UInt32</a></td><td>
Generates a cryptographically strong unsigned 32-bit random integer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Security_Cryptography_Random_UInt64">UInt64</a></td><td>
Generates a cryptographically strong unsigned 64-bit random integer.</td></tr></table>&nbsp;
<a href="#random-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Random_Between">Between</a></td><td>
Generates a semi cryptographically strong random integer between specified values. i.e. [*startNumber*-*stopNumber*)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Random_ByteBetween">ByteBetween</a></td><td>
Generates a cryptographically strong 8-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Random_GetBytes">GetBytes</a></td><td>
Fills an array of bytes with a cryptographically strong sequence of random values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Random_Int16Between">Int16Between</a></td><td>
Generates a cryptographically strong 16-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Random_Int24Between">Int24Between(Int24, Int24)</a></td><td>
Generates a cryptographically strong 24-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Random_Int24Between_1">Int24Between(UInt24, UInt24)</a></td><td>
Generates a cryptographically strong unsigned 24-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Random_Int32Between">Int32Between</a></td><td>
Generates a cryptographically strong 32-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Random_Int64Between">Int64Between</a></td><td>
Generates a cryptographically strong 64-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Random_UInt16Between">UInt16Between</a></td><td>
Generates a cryptographically strong unsigned 16-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Random_UInt32Between">UInt32Between</a></td><td>
Generates a cryptographically strong unsigned 32-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_Cryptography_Random_UInt64Between">UInt64Between</a></td><td>
Generates a cryptographically strong unsigned 64-bit random integer between specified values. i.e. [*startNumber*-*stopNumber*)</td></tr></table>&nbsp;
<a href="#random-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Security_Cryptography">GSF.Security.Cryptography Namespace</a><br />
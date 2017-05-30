# BitMath Class
 

Contains some random and useful functions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.BitMath<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class BitMath
```

**VB**<br />
``` VB
Public NotInheritable Class BitMath
```

**C++**<br />
``` C++
public ref class BitMath abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type BitMath =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.BitMath = function();

Type.createClass(
	'GSF.BitMath');
```

The BitMath type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CountBitsCleared">CountBitsCleared(UInt32)</a></td><td>
Counts the number of bits that are not set</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CountBitsCleared_1">CountBitsCleared(UInt64)</a></td><td>
Counts the number of bits that are not set</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CountBitsSet">CountBitsSet(UInt32)</a></td><td>
Counts the number of bits that are set</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CountBitsSet_1">CountBitsSet(UInt64)</a></td><td>
Counts the number of bits that are set</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CountLeadingOnes">CountLeadingOnes(UInt32)</a></td><td>
Counts the number of consecutive 1's starting from the highest bit working down.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CountLeadingOnes_1">CountLeadingOnes(UInt64)</a></td><td>
Counts the number of consecutive 1's starting from the highest bit working down.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CountLeadingZeros">CountLeadingZeros(UInt32)</a></td><td>
Counts the number of consecutive 0's starting from the highest bit working down.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CountLeadingZeros_1">CountLeadingZeros(UInt64)</a></td><td>
Counts the number of consecutive 0's starting from the highest bit working down.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CountTrailingOnes">CountTrailingOnes(UInt32)</a></td><td>
Counts the number of consecutive 1's starting from the lowest bit working up.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CountTrailingOnes_1">CountTrailingOnes(UInt64)</a></td><td>
Counts the number of consecutive 1's starting from the lowest bit working up.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CountTrailingZeros">CountTrailingZeros(UInt32)</a></td><td>
Counts the number of consecutive 0's starting from the lowest bit working up.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CountTrailingZeros_1">CountTrailingZeros(UInt64)</a></td><td>
Counts the number of consecutive 0's starting from the lowest bit working up.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_CreateBitMask">CreateBitMask</a></td><td>
Creates a bit mask for a number with the given number of bits.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_GetClearedBitPositions">GetClearedBitPositions(UInt32)</a></td><td>
Returns the bit position for every bit that is cleared in the provided value. Bit positions are defined as 0-31;</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_GetClearedBitPositions_1">GetClearedBitPositions(UInt64)</a></td><td>
Returns the bit position for every bit that is cleared in the provided value. Bit positions are defined as 0-63;</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_GetSetBitPositions">GetSetBitPositions(UInt32)</a></td><td>
Returns the bit position for every bit that is set in the provided value. Bit positions are defined as 0-31;</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_GetSetBitPositions_1">GetSetBitPositions(UInt64)</a></td><td>
Returns the bit position for every bit that is set in the provided value. Bit positions are defined as 0-63;</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_IsPowerOfTwo">IsPowerOfTwo(Int32)</a></td><td>
Determines if the number is a power of 2.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_IsPowerOfTwo_1">IsPowerOfTwo(Int64)</a></td><td>
Determines if the number is a power of 2.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_IsPowerOfTwo_2">IsPowerOfTwo(UInt32)</a></td><td>
Determines if the number is a power of 2.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_IsPowerOfTwo_3">IsPowerOfTwo(UInt64)</a></td><td>
Determines if the number is a power of 2.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_RoundDownToNearestPowerOfTwo">RoundDownToNearestPowerOfTwo(UInt32)</a></td><td>
Rounds a number down to the nearest power of 2. If the value is a power of two, the same value is returned. If value is zero, 1 is returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_RoundDownToNearestPowerOfTwo_1">RoundDownToNearestPowerOfTwo(UInt64)</a></td><td>
Rounds a number down to the nearest power of 2. If the value is a power of two, the same value is returned. If value is zero, one is returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_RoundUpToNearestPowerOfTwo">RoundUpToNearestPowerOfTwo(UInt32)</a></td><td>
Rounds a number up to the nearest power of 2. If the value is a power of two, the same value is returned. If the value is larger than the largest power of 2. It is rounded down.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BitMath_RoundUpToNearestPowerOfTwo_1">RoundUpToNearestPowerOfTwo(UInt64)</a></td><td>
Rounds a number up to the nearest power of 2. If the value is a power of two, the same value is returned. If the value is larger than the largest power of 2. It is rounded down.</td></tr></table>&nbsp;
<a href="#bitmath-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />
# PERUnalignedDecoder Class
 

\[Missing <summary> documentation for "T:GSF.ASN1.Coders.PER.PERUnalignedDecoder"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_ASN1_Coders_Decoder">GSF.ASN1.Coders.Decoder</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">GSF.ASN1.Coders.PER.PERAlignedDecoder</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.ASN1.Coders.PER.PERUnalignedDecoder<br />
**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class PERUnalignedDecoder : <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>
```

**VB**<br />
``` VB
Public Class PERUnalignedDecoder
	Inherits <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>
```

**C++**<br />
``` C++
public ref class PERUnalignedDecoder : public <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>
```

**F#**<br />
``` F#
type PERUnalignedDecoder =  
    class
        inherit <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ASN1.Coders.PER.PERUnalignedDecoder = function();

Type.createClass(
	'GSF.ASN1.Coders.PER.PERUnalignedDecoder',
	<a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">GSF.ASN1.Coders.PER.PERAlignedDecoder</a>);
```

The PERUnalignedDecoder type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERUnalignedDecoder__ctor">PERUnalignedDecoder</a></td><td>
Initializes a new instance of the PERUnalignedDecoder class</td></tr></table>&nbsp;
<a href="#perunaligneddecoder-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_createInstanceForElement">createInstanceForElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decode__1">decode(T)</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeAny">decodeAny</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeBitString">decodeBitString</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeBoolean">decodeBoolean</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeBoxedType">decodeBoxedType</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeChoice">decodeChoice</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeClassType">decodeClassType</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeConstraintLengthDeterminant">decodeConstraintLengthDeterminant</a></td><td>
Decode the constraint length determinant. ITU-T X.691. 10.9. General rules for encoding a length determinant
 (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERUnalignedDecoder_decodeConstraintNumber">decodeConstraintNumber</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeConstraintNumber">PERAlignedDecoder.decodeConstraintNumber(Int64, Int64, BitArrayInputStream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeCSElement">decodeCSElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeCSEnum">decodeCSEnum</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeElement">decodeElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeEnum">decodeEnum</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeEnumItem">decodeEnumItem</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeInteger">decodeInteger</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeIntegerValueAsBytes">decodeIntegerValueAsBytes</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeLength">decodeLength</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeLengthDeterminant">decodeLengthDeterminant</a></td><td>
Decode the length determinant ITU-T X.691. 10.9. General rules for encoding a length determinant
 (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeNormallySmallNumber">decodeNormallySmallNumber</a></td><td>
Decode the normally small number ITU-T X.691. 10.6 NOTE – (Tutorial) This procedure is used when encoding a non-negative whole number that is expected to be small, but whose size is potentially unlimited due to the presence of an extension marker. An example is a choice index.
 (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeNull">decodeNull</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeObjectIdentifier">decodeObjectIdentifier</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeOctetString">decodeOctetString</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodePreparedElement">decodePreparedElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeReal">decodeReal</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeSemiConstraintNumber">decodeSemiConstraintNumber</a></td><td>
Decode the semi-constrained whole number ITU-T X.691. 10.7. NOTE – (Tutorial) This procedure is used when a lower bound can be identified but not an upper bound. The encoding procedure places the offset from the lower bound into the minimum number of octets as a non-negative-binary-integer, and requires an explicit length encoding (typically a single octet) as specified in later procedures.
 (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeSequence">decodeSequence</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeSequenceField">decodeSequenceField</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeSequenceOf">decodeSequenceOf</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERUnalignedDecoder_decodeString">decodeString</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeString">PERAlignedDecoder.decodeString(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeStringLength2">decodeStringLength2</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeTag">decodeTag</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_decodeUnconstraintNumber">decodeUnconstraintNumber</a></td><td>
Decode the unconstrained whole number ITU-T X.691. 10.8. NOTE – (Tutorial) This case only arises in the encoding of the value of an integer type with no lower bound. The procedure encodes the value as a 2's-complement-binary-integer into the minimum number of octets required to accommodate the encoding, and requires an explicit length encoding (typically a single octet) as specified in later procedures.
 (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_getSequencePreambleBitLen">getSequencePreambleBitLen</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">PERAlignedDecoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_initDefaultValues">initDefaultValues</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_invokeSelectMethodForField">invokeSelectMethodForField</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_invokeSetterMethodForField">invokeSetterMethodForField</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERUnalignedDecoder_skipAlignedBits">skipAlignedBits</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_PER_PERAlignedDecoder_skipAlignedBits">PERAlignedDecoder.skipAlignedBits(Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#perunaligneddecoder-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#perunaligneddecoder-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />
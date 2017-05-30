# PERUnalignedEncoder Class
 

\[Missing <summary> documentation for "T:GSF.ASN1.Coders.PER.PERUnalignedEncoder"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_ASN1_Coders_Encoder">GSF.ASN1.Coders.Encoder</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">GSF.ASN1.Coders.PER.PERAlignedEncoder</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.ASN1.Coders.PER.PERUnalignedEncoder<br />
**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class PERUnalignedEncoder : <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>
```

**VB**<br />
``` VB
Public Class PERUnalignedEncoder
	Inherits <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>
```

**C++**<br />
``` C++
public ref class PERUnalignedEncoder : public <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>
```

**F#**<br />
``` F#
type PERUnalignedEncoder =  
    class
        inherit <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ASN1.Coders.PER.PERUnalignedEncoder = function();

Type.createClass(
	'GSF.ASN1.Coders.PER.PERUnalignedEncoder',
	<a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">GSF.ASN1.Coders.PER.PERAlignedEncoder</a>);
```

The PERUnalignedEncoder type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERUnalignedEncoder__ctor">PERUnalignedEncoder</a></td><td>
Initializes a new instance of the PERUnalignedEncoder class</td></tr></table>&nbsp;
<a href="#perunalignedencoder-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERUnalignedEncoder_doAlign">doAlign</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_doAlign">PERAlignedEncoder.doAlign(Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encode__1">encode(T)</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeAny">encodeAny</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeBitString">encodeBitString</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeBoolean">encodeBoolean</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeBoxedType">encodeBoxedType</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeChoice">encodeChoice</a></td><td>
Encoding of the choice structure ITU-T X.691. 22. NOTE – (Tutorial) A choice type is encoded by encoding an index specifying the chosen alternative. This is encoded as for a constrained integer (unless the extension marker is present in the choice type, in which case it is a normally small non-negative whole number) and would therefore typically occupy a fixed length bit-field of the minimum number of bits needed to encode the index. (Although it could in principle be arbitrarily large.) This is followed by the encoding of the chosen alternative, with alternatives that are extension additions encoded as if they were the value of an open type field. Where the choice has only one alternative, there is no encoding for the index.
 (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeChoicePreamble">encodeChoicePreamble</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeClassType">encodeClassType</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeConstraintLengthDeterminant">encodeConstraintLengthDeterminant</a></td><td>
Encoding constraint length determinant procedure. ITU-T X.691. 10.9. General rules for encoding a length determinant
 (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERUnalignedEncoder_encodeConstraintNumber">encodeConstraintNumber</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeConstraintNumber">PERAlignedEncoder.encodeConstraintNumber(Int64, Int64, Int64, BitArrayOutputStream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeCSElement">encodeCSElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeCSEnum">encodeCSEnum</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeElement">encodeElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeEnum">encodeEnum</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeEnumItem">encodeEnumItem</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeInteger">encodeInteger</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeIntegerValueAsBytes">encodeIntegerValueAsBytes</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeLength">encodeLength</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeLengthDeterminant">encodeLengthDeterminant</a></td><td>
Encoding length determinant procedure. ITU-T X.691. 10.9. General rules for encoding a length determinant
 (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeNormallySmallNumber">encodeNormallySmallNumber</a></td><td>
Encode normally small number ITU-T X.691. 10.6 NOTE – (Tutorial) This procedure is used when encoding a non-negative whole number that is expected to be small, but whose size is potentially unlimited due to the presence of an extension marker. An example is a choice index.
 (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeNull">encodeNull</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeObjectIdentifier">encodeObjectIdentifier</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeOctetString">encodeOctetString</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodePreparedElement">encodePreparedElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeReal">encodeReal</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeSemiConstraintNumber">encodeSemiConstraintNumber</a></td><td>
Encoding of a semi-constrained whole number ITU-T X.691. 10.7. NOTE – (Tutorial) This procedure is used when a lower bound can be identified but not an upper bound. The encoding procedure places the offset from the lower bound into the minimum number of octets as a non-negative-binary-integer, and requires an explicit length encoding (typically a single octet) as specified in later procedures.
 (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeSequence">encodeSequence</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeSequenceField">encodeSequenceField</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeSequenceOf">encodeSequenceOf</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeSequencePreamble">encodeSequencePreamble</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeSet">encodeSet</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERUnalignedEncoder_encodeString">encodeString</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeString">PERAlignedEncoder.encodeString(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_PER_PERAlignedEncoder_encodeUnconstraintNumber">encodeUnconstraintNumber</a></td><td>
Encoding of a unconstrained whole number ITU-T X.691. 10.8. NOTE – (Tutorial) This case only arises in the encoding of the value of an integer type with no lower bound. The procedure encodes the value as a 2's-complement-binary-integer into the minimum number of octets required to accommodate the encoding, and requires an explicit length encoding (typically a single octet) as specified in later procedures.
 (Inherited from <a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_getChoiceSelectedElement">getChoiceSelectedElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_invokeGetterMethodForField">invokeGetterMethodForField</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_invokeSelectedMethodForField">invokeSelectedMethodForField</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#perunalignedencoder-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#perunalignedencoder-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />
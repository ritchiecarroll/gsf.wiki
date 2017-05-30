# BERDecoder Class
 

\[Missing <summary> documentation for "T:GSF.ASN1.Coders.BER.BERDecoder"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_ASN1_Coders_Decoder">GSF.ASN1.Coders.Decoder</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.ASN1.Coders.BER.BERDecoder<br />
**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_BER">GSF.ASN1.Coders.BER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class BERDecoder : <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>
```

**VB**<br />
``` VB
Public Class BERDecoder
	Inherits <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>
```

**C++**<br />
``` C++
public ref class BERDecoder : public <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>
```

**F#**<br />
``` F#
type BERDecoder =  
    class
        inherit <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ASN1.Coders.BER.BERDecoder = function();

Type.createClass(
	'GSF.ASN1.Coders.BER.BERDecoder',
	<a href="T_GSF_ASN1_Coders_Decoder">GSF.ASN1.Coders.Decoder</a>);
```

The BERDecoder type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder__ctor">BERDecoder</a></td><td>
Initializes a new instance of the BERDecoder class</td></tr></table>&nbsp;
<a href="#berdecoder-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_checkTagForObject">checkTagForObject</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_createInstanceForElement">createInstanceForElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decode__1">decode(T)</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeAny">decodeAny</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeAny">Decoder.decodeAny(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeBitString">decodeBitString</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeBitString">Decoder.decodeBitString(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeBoolean">decodeBoolean</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeBoolean">Decoder.decodeBoolean(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeBoxedType">decodeBoxedType</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeChoice">decodeChoice</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeChoice">Decoder.decodeChoice(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeClassType">decodeClassType</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeCSElement">decodeCSElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeCSEnum">decodeCSEnum</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeElement">decodeElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeEnum">decodeEnum</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeEnumItem">decodeEnumItem</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeEnumItem">Decoder.decodeEnumItem(DecodedObject(Object), Type, Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeInteger">decodeInteger</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeInteger">Decoder.decodeInteger(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeIntegerValue">decodeIntegerValue</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeLength">decodeLength</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeLongValue">decodeLongValue(Stream)</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeLongValue_1">decodeLongValue(Stream, DecodedObject(Int32))</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeNull">decodeNull</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeNull">Decoder.decodeNull(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeObjectIdentifier">decodeObjectIdentifier</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeObjectIdentifier">Decoder.decodeObjectIdentifier(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeOctetString">decodeOctetString</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeOctetString">Decoder.decodeOctetString(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodePreparedElement">decodePreparedElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeReal">decodeReal</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeReal">Decoder.decodeReal(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeSequence">decodeSequence</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeSequence">Decoder.decodeSequence(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeSequenceField">decodeSequenceField</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeSequenceOf">decodeSequenceOf</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeSequenceOf">Decoder.decodeSequenceOf(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeSet">decodeSet</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeString">decodeString</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeString">Decoder.decodeString(DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BERDecoder_decodeTag">decodeTag</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Decoder_decodeTag">Decoder.decodeTag(Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_initDefaultValues">initDefaultValues</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_invokeSelectMethodForField">invokeSelectMethodForField</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_invokeSetterMethodForField">invokeSetterMethodForField</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Decoder">Decoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#berdecoder-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#berdecoder-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ASN1_Coders_BER">GSF.ASN1.Coders.BER Namespace</a><br />
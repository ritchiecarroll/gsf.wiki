# Decoder Class
 

\[Missing <summary> documentation for "T:GSF.ASN1.Coders.Decoder"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.ASN1.Coders.Decoder<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ASN1_Coders_BER_BERDecoder">GSF.ASN1.Coders.BER.BERDecoder</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ASN1_Coders_PER_PERAlignedDecoder">GSF.ASN1.Coders.PER.PERAlignedDecoder</a><br />
**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders">GSF.ASN1.Coders</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class Decoder : <a href="T_GSF_ASN1_Coders_IASN1TypesDecoder">IASN1TypesDecoder</a>, 
	<a href="T_GSF_ASN1_IDecoder">IDecoder</a>
```

**VB**<br />
``` VB
Public MustInherit Class Decoder
	Implements <a href="T_GSF_ASN1_Coders_IASN1TypesDecoder">IASN1TypesDecoder</a>, <a href="T_GSF_ASN1_IDecoder">IDecoder</a>
```

**C++**<br />
``` C++
public ref class Decoder abstract : <a href="T_GSF_ASN1_Coders_IASN1TypesDecoder">IASN1TypesDecoder</a>, 
	<a href="T_GSF_ASN1_IDecoder">IDecoder</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type Decoder =  
    class
        interface <a href="T_GSF_ASN1_Coders_IASN1TypesDecoder">IASN1TypesDecoder</a>
        interface <a href="T_GSF_ASN1_IDecoder">IDecoder</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ASN1.Coders.Decoder = function();

Type.createClass(
	'GSF.ASN1.Coders.Decoder',
	null,
	<a href="T_GSF_ASN1_Coders_IASN1TypesDecoder">GSF.ASN1.Coders.IASN1TypesDecoder</a>,
	<a href="T_GSF_ASN1_IDecoder">GSF.ASN1.IDecoder</a>);
```

The Decoder type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_Decoder__ctor">Decoder</a></td><td>
Initializes a new instance of the Decoder class</td></tr></table>&nbsp;
<a href="#decoder-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_createInstanceForElement">createInstanceForElement</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decode__1">decode(T)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeAny">decodeAny</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeBitString">decodeBitString</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeBoolean">decodeBoolean</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeBoxedType">decodeBoxedType</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeChoice">decodeChoice</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeClassType">decodeClassType</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeCSElement">decodeCSElement</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeCSEnum">decodeCSEnum</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeElement">decodeElement</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeEnum">decodeEnum</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeEnumItem">decodeEnumItem</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeInteger">decodeInteger</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeNull">decodeNull</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeObjectIdentifier">decodeObjectIdentifier</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeOctetString">decodeOctetString</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodePreparedElement">decodePreparedElement</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeReal">decodeReal</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeSequence">decodeSequence</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeSequenceField">decodeSequenceField</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeSequenceOf">decodeSequenceOf</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeString">decodeString</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_decodeTag">decodeTag</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_initDefaultValues">initDefaultValues</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_invokeSelectMethodForField">invokeSelectMethodForField</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Decoder_invokeSetterMethodForField">invokeSetterMethodForField</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#decoder-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#decoder-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ASN1_Coders">GSF.ASN1.Coders Namespace</a><br />
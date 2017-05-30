# Encoder Class
 

\[Missing <summary> documentation for "T:GSF.ASN1.Coders.Encoder"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.ASN1.Coders.Encoder<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ASN1_Coders_BER_BEREncoder">GSF.ASN1.Coders.BER.BEREncoder</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">GSF.ASN1.Coders.PER.PERAlignedEncoder</a><br />
**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders">GSF.ASN1.Coders</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class Encoder : <a href="T_GSF_ASN1_Coders_IASN1TypesEncoder">IASN1TypesEncoder</a>, 
	<a href="T_GSF_ASN1_IEncoder">IEncoder</a>
```

**VB**<br />
``` VB
Public MustInherit Class Encoder
	Implements <a href="T_GSF_ASN1_Coders_IASN1TypesEncoder">IASN1TypesEncoder</a>, <a href="T_GSF_ASN1_IEncoder">IEncoder</a>
```

**C++**<br />
``` C++
public ref class Encoder abstract : <a href="T_GSF_ASN1_Coders_IASN1TypesEncoder">IASN1TypesEncoder</a>, 
	<a href="T_GSF_ASN1_IEncoder">IEncoder</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type Encoder =  
    class
        interface <a href="T_GSF_ASN1_Coders_IASN1TypesEncoder">IASN1TypesEncoder</a>
        interface <a href="T_GSF_ASN1_IEncoder">IEncoder</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ASN1.Coders.Encoder = function();

Type.createClass(
	'GSF.ASN1.Coders.Encoder',
	null,
	<a href="T_GSF_ASN1_Coders_IASN1TypesEncoder">GSF.ASN1.Coders.IASN1TypesEncoder</a>,
	<a href="T_GSF_ASN1_IEncoder">GSF.ASN1.IEncoder</a>);
```

The Encoder type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_Encoder__ctor">Encoder</a></td><td>
Initializes a new instance of the Encoder class</td></tr></table>&nbsp;
<a href="#encoder-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encode__1">encode(T)</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeAny">encodeAny</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeBitString">encodeBitString</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeBoolean">encodeBoolean</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeBoxedType">encodeBoxedType</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeChoice">encodeChoice</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeClassType">encodeClassType</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeCSElement">encodeCSElement</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeCSEnum">encodeCSEnum</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeElement">encodeElement</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeEnum">encodeEnum</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeEnumItem">encodeEnumItem</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeInteger">encodeInteger</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeNull">encodeNull</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeObjectIdentifier">encodeObjectIdentifier</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeOctetString">encodeOctetString</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodePreparedElement">encodePreparedElement</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeReal">encodeReal</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeSequence">encodeSequence</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeSequenceField">encodeSequenceField</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeSequenceOf">encodeSequenceOf</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeString">encodeString</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_getChoiceSelectedElement">getChoiceSelectedElement</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_invokeGetterMethodForField">invokeGetterMethodForField</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_invokeSelectedMethodForField">invokeSelectedMethodForField</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#encoder-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#encoder-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ASN1_Coders">GSF.ASN1.Coders Namespace</a><br />
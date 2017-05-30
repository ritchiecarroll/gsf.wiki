# BEREncoder Class
 

\[Missing <summary> documentation for "T:GSF.ASN1.Coders.BER.BEREncoder"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_ASN1_Coders_Encoder">GSF.ASN1.Coders.Encoder</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.ASN1.Coders.BER.BEREncoder<br />
**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_BER">GSF.ASN1.Coders.BER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class BEREncoder : <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>
```

**VB**<br />
``` VB
Public Class BEREncoder
	Inherits <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>
```

**C++**<br />
``` C++
public ref class BEREncoder : public <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>
```

**F#**<br />
``` F#
type BEREncoder =  
    class
        inherit <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ASN1.Coders.BER.BEREncoder = function();

Type.createClass(
	'GSF.ASN1.Coders.BER.BEREncoder',
	<a href="T_GSF_ASN1_Coders_Encoder">GSF.ASN1.Coders.Encoder</a>);
```

The BEREncoder type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder__ctor">BEREncoder</a></td><td>
Initializes a new instance of the BEREncoder class</td></tr></table>&nbsp;
<a href="#berencoder-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encode__1">encode(T)</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encode__1">Encoder.encode(T)(T, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeAny">encodeAny</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeAny">Encoder.encodeAny(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeBitString">encodeBitString</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeBitString">Encoder.encodeBitString(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeBoolean">encodeBoolean</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeBoolean">Encoder.encodeBoolean(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeBoxedType">encodeBoxedType</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeChoice">encodeChoice</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeChoice">Encoder.encodeChoice(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeClassType">encodeClassType</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeCSElement">encodeCSElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeCSEnum">encodeCSEnum</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeElement">encodeElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeEnum">encodeEnum</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeEnumItem">encodeEnumItem</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeEnumItem">Encoder.encodeEnumItem(Object, Type, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeHeader">encodeHeader</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeInteger">encodeInteger</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeInteger">Encoder.encodeInteger(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeIntegerValue">encodeIntegerValue</a></td><td /></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeLength">encodeLength</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeNull">encodeNull</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeNull">Encoder.encodeNull(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeObjectIdentifier">encodeObjectIdentifier</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeObjectIdentifier">Encoder.encodeObjectIdentifier(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeOctetString">encodeOctetString</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeOctetString">Encoder.encodeOctetString(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodePreparedElement">encodePreparedElement</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeReal">encodeReal</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeReal">Encoder.encodeReal(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeSequence">encodeSequence</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeSequence">Encoder.encodeSequence(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_Encoder_encodeSequenceField">encodeSequenceField</a></td><td> (Inherited from <a href="T_GSF_ASN1_Coders_Encoder">Encoder</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeSequenceOf">encodeSequenceOf</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeSequenceOf">Encoder.encodeSequenceOf(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeString">encodeString</a></td><td> (Overrides <a href="M_GSF_ASN1_Coders_Encoder_encodeString">Encoder.encodeString(Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ASN1_Coders_BER_BEREncoder_encodeTag">encodeTag</a></td><td /></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
<a href="#berencoder-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#berencoder-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ASN1_Coders_BER">GSF.ASN1.Coders.BER Namespace</a><br />
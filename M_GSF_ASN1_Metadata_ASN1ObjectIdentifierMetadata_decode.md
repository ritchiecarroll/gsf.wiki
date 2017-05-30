# ASN1ObjectIdentifierMetadata.decode Method 
 

\[Missing <summary> documentation for "M:GSF.ASN1.Metadata.ASN1ObjectIdentifierMetadata.decode(GSF.ASN1.Coders.IASN1TypesDecoder,GSF.ASN1.Coders.DecodedObject{System.Object},System.Type,GSF.ASN1.Coders.ElementInfo,System.IO.Stream)"\]

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Metadata">GSF.ASN1.Metadata</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> decode(
	<a href="T_GSF_ASN1_Coders_IASN1TypesDecoder">IASN1TypesDecoder</a> decoder,
	<a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> decodedTag,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> objectClass,
	<a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> elementInfo,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream
)
```

**VB**<br />
``` VB
Public Overrides Function decode ( 
	decoder As <a href="T_GSF_ASN1_Coders_IASN1TypesDecoder">IASN1TypesDecoder</a>,
	decodedTag As <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>),
	objectClass As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	elementInfo As <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a>,
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
) As <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ decode(
	<a href="T_GSF_ASN1_Coders_IASN1TypesDecoder">IASN1TypesDecoder</a>^ decoder, 
	<a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ decodedTag, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ objectClass, 
	<a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a>^ elementInfo, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream
) override
```

**F#**<br />
``` F#
abstract decode : 
        decoder : <a href="T_GSF_ASN1_Coders_IASN1TypesDecoder">IASN1TypesDecoder</a> * 
        decodedTag : <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> * 
        objectClass : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        elementInfo : <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> 
override decode : 
        decoder : <a href="T_GSF_ASN1_Coders_IASN1TypesDecoder">IASN1TypesDecoder</a> * 
        decodedTag : <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> * 
        objectClass : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        elementInfo : <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> 
```

**JavaScript**<br />
``` JavaScript
function decode(decoder, decodedTag, objectClass, elementInfo, stream);
```


#### Parameters
&nbsp;<dl><dt>decoder</dt><dd>Type: <a href="T_GSF_ASN1_Coders_IASN1TypesDecoder">GSF.ASN1.Coders.IASN1TypesDecoder</a><br />\[Missing <param name="decoder"/> documentation for "M:GSF.ASN1.Metadata.ASN1ObjectIdentifierMetadata.decode(GSF.ASN1.Coders.IASN1TypesDecoder,GSF.ASN1.Coders.DecodedObject{System.Object},System.Type,GSF.ASN1.Coders.ElementInfo,System.IO.Stream)"\]</dd><dt>decodedTag</dt><dd>Type: <a href="T_GSF_ASN1_Coders_DecodedObject_1">GSF.ASN1.Coders.DecodedObject</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />\[Missing <param name="decodedTag"/> documentation for "M:GSF.ASN1.Metadata.ASN1ObjectIdentifierMetadata.decode(GSF.ASN1.Coders.IASN1TypesDecoder,GSF.ASN1.Coders.DecodedObject{System.Object},System.Type,GSF.ASN1.Coders.ElementInfo,System.IO.Stream)"\]</dd><dt>objectClass</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />\[Missing <param name="objectClass"/> documentation for "M:GSF.ASN1.Metadata.ASN1ObjectIdentifierMetadata.decode(GSF.ASN1.Coders.IASN1TypesDecoder,GSF.ASN1.Coders.DecodedObject{System.Object},System.Type,GSF.ASN1.Coders.ElementInfo,System.IO.Stream)"\]</dd><dt>elementInfo</dt><dd>Type: <a href="T_GSF_ASN1_Coders_ElementInfo">GSF.ASN1.Coders.ElementInfo</a><br />\[Missing <param name="elementInfo"/> documentation for "M:GSF.ASN1.Metadata.ASN1ObjectIdentifierMetadata.decode(GSF.ASN1.Coders.IASN1TypesDecoder,GSF.ASN1.Coders.DecodedObject{System.Object},System.Type,GSF.ASN1.Coders.ElementInfo,System.IO.Stream)"\]</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Metadata.ASN1ObjectIdentifierMetadata.decode(GSF.ASN1.Coders.IASN1TypesDecoder,GSF.ASN1.Coders.DecodedObject{System.Object},System.Type,GSF.ASN1.Coders.ElementInfo,System.IO.Stream)"\]</dd></dl>

#### Return Value
Type: <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />\[Missing <returns> documentation for "M:GSF.ASN1.Metadata.ASN1ObjectIdentifierMetadata.decode(GSF.ASN1.Coders.IASN1TypesDecoder,GSF.ASN1.Coders.DecodedObject{System.Object},System.Type,GSF.ASN1.Coders.ElementInfo,System.IO.Stream)"\]

#### Implements
<a href="M_GSF_ASN1_Metadata_IASN1Metadata_decode">IASN1Metadata.decode(IASN1TypesDecoder, DecodedObject(Object), Type, ElementInfo, Stream)</a><br />

## See Also


#### Reference
<a href="T_GSF_ASN1_Metadata_ASN1ObjectIdentifierMetadata">ASN1ObjectIdentifierMetadata Class</a><br /><a href="N_GSF_ASN1_Metadata">GSF.ASN1.Metadata Namespace</a><br />
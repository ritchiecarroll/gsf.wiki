# Decoder.decodeSequenceField Method 
 

\[Missing <summary> documentation for "M:GSF.ASN1.Coders.Decoder.decodeSequenceField(GSF.ASN1.Coders.DecodedObject{System.Object},System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo,System.Boolean)"\]

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders">GSF.ASN1.Coders</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> decodeSequenceField(
	<a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> fieldTag,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sequenceObj,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> fieldIdx,
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> field,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream,
	<a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> elementInfo,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> checkOptional
)
```

**VB**<br />
``` VB
Public Overridable Function decodeSequenceField ( 
	fieldTag As <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>),
	sequenceObj As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	fieldIdx As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	field As <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>,
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	elementInfo As <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a>,
	checkOptional As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ decodeSequenceField(
	<a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ fieldTag, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sequenceObj, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> fieldIdx, 
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>^ field, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream, 
	<a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a>^ elementInfo, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> checkOptional
)
```

**F#**<br />
``` F#
abstract decodeSequenceField : 
        fieldTag : <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> * 
        sequenceObj : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        fieldIdx : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        field : <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        elementInfo : <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> * 
        checkOptional : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> 
override decodeSequenceField : 
        fieldTag : <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> * 
        sequenceObj : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        fieldIdx : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        field : <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        elementInfo : <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> * 
        checkOptional : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> 
```

**JavaScript**<br />
``` JavaScript
function decodeSequenceField(fieldTag, sequenceObj, fieldIdx, field, stream, elementInfo, checkOptional);
```


#### Parameters
&nbsp;<dl><dt>fieldTag</dt><dd>Type: <a href="T_GSF_ASN1_Coders_DecodedObject_1">GSF.ASN1.Coders.DecodedObject</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />\[Missing <param name="fieldTag"/> documentation for "M:GSF.ASN1.Coders.Decoder.decodeSequenceField(GSF.ASN1.Coders.DecodedObject{System.Object},System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo,System.Boolean)"\]</dd><dt>sequenceObj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />\[Missing <param name="sequenceObj"/> documentation for "M:GSF.ASN1.Coders.Decoder.decodeSequenceField(GSF.ASN1.Coders.DecodedObject{System.Object},System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo,System.Boolean)"\]</dd><dt>fieldIdx</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="fieldIdx"/> documentation for "M:GSF.ASN1.Coders.Decoder.decodeSequenceField(GSF.ASN1.Coders.DecodedObject{System.Object},System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo,System.Boolean)"\]</dd><dt>field</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">System.Reflection.PropertyInfo</a><br />\[Missing <param name="field"/> documentation for "M:GSF.ASN1.Coders.Decoder.decodeSequenceField(GSF.ASN1.Coders.DecodedObject{System.Object},System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo,System.Boolean)"\]</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.Decoder.decodeSequenceField(GSF.ASN1.Coders.DecodedObject{System.Object},System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo,System.Boolean)"\]</dd><dt>elementInfo</dt><dd>Type: <a href="T_GSF_ASN1_Coders_ElementInfo">GSF.ASN1.Coders.ElementInfo</a><br />\[Missing <param name="elementInfo"/> documentation for "M:GSF.ASN1.Coders.Decoder.decodeSequenceField(GSF.ASN1.Coders.DecodedObject{System.Object},System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo,System.Boolean)"\]</dd><dt>checkOptional</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="checkOptional"/> documentation for "M:GSF.ASN1.Coders.Decoder.decodeSequenceField(GSF.ASN1.Coders.DecodedObject{System.Object},System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.Decoder.decodeSequenceField(GSF.ASN1.Coders.DecodedObject{System.Object},System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo,System.Boolean)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_Decoder">Decoder Class</a><br /><a href="N_GSF_ASN1_Coders">GSF.ASN1.Coders Namespace</a><br />
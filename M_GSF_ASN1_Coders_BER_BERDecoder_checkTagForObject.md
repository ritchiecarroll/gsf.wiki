# BERDecoder.checkTagForObject Method 
 

\[Missing <summary> documentation for "M:GSF.ASN1.Coders.BER.BERDecoder.checkTagForObject(GSF.ASN1.Coders.DecodedObject{System.Object},System.Int32,System.Int32,System.Int32,GSF.ASN1.Coders.ElementInfo)"\]

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_BER">GSF.ASN1.Coders.BER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> checkTagForObject(
	<a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> decodedTag,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> tagClass,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> elementType,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> universalTag,
	<a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> elementInfo
)
```

**VB**<br />
``` VB
Protected Function checkTagForObject ( 
	decodedTag As <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>),
	tagClass As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	elementType As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	universalTag As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	elementInfo As <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> checkTagForObject(
	<a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ decodedTag, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> tagClass, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> elementType, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> universalTag, 
	<a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a>^ elementInfo
)
```

**F#**<br />
``` F#
member checkTagForObject : 
        decodedTag : <a href="T_GSF_ASN1_Coders_DecodedObject_1">DecodedObject</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> * 
        tagClass : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        elementType : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        universalTag : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        elementInfo : <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function checkTagForObject(decodedTag, tagClass, elementType, universalTag, elementInfo);
```


#### Parameters
&nbsp;<dl><dt>decodedTag</dt><dd>Type: <a href="T_GSF_ASN1_Coders_DecodedObject_1">GSF.ASN1.Coders.DecodedObject</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />\[Missing <param name="decodedTag"/> documentation for "M:GSF.ASN1.Coders.BER.BERDecoder.checkTagForObject(GSF.ASN1.Coders.DecodedObject{System.Object},System.Int32,System.Int32,System.Int32,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>tagClass</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="tagClass"/> documentation for "M:GSF.ASN1.Coders.BER.BERDecoder.checkTagForObject(GSF.ASN1.Coders.DecodedObject{System.Object},System.Int32,System.Int32,System.Int32,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>elementType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="elementType"/> documentation for "M:GSF.ASN1.Coders.BER.BERDecoder.checkTagForObject(GSF.ASN1.Coders.DecodedObject{System.Object},System.Int32,System.Int32,System.Int32,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>universalTag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="universalTag"/> documentation for "M:GSF.ASN1.Coders.BER.BERDecoder.checkTagForObject(GSF.ASN1.Coders.DecodedObject{System.Object},System.Int32,System.Int32,System.Int32,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>elementInfo</dt><dd>Type: <a href="T_GSF_ASN1_Coders_ElementInfo">GSF.ASN1.Coders.ElementInfo</a><br />\[Missing <param name="elementInfo"/> documentation for "M:GSF.ASN1.Coders.BER.BERDecoder.checkTagForObject(GSF.ASN1.Coders.DecodedObject{System.Object},System.Int32,System.Int32,System.Int32,GSF.ASN1.Coders.ElementInfo)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.BER.BERDecoder.checkTagForObject(GSF.ASN1.Coders.DecodedObject{System.Object},System.Int32,System.Int32,System.Int32,GSF.ASN1.Coders.ElementInfo)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_BER_BERDecoder">BERDecoder Class</a><br /><a href="N_GSF_ASN1_Coders_BER">GSF.ASN1.Coders.BER Namespace</a><br />
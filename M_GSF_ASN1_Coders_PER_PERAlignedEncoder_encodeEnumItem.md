# PERAlignedEncoder.encodeEnumItem Method 
 

\[Missing <summary> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeEnumItem(System.Object,System.Type,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeEnumItem(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> enumConstant,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> enumClass,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream,
	<a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> elementInfo
)
```

**VB**<br />
``` VB
Public Overrides Function encodeEnumItem ( 
	enumConstant As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	enumClass As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	elementInfo As <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeEnumItem(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ enumConstant, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ enumClass, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream, 
	<a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a>^ elementInfo
) override
```

**F#**<br />
``` F#
abstract encodeEnumItem : 
        enumConstant : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        enumClass : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        elementInfo : <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override encodeEnumItem : 
        enumConstant : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        enumClass : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        elementInfo : <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function encodeEnumItem(enumConstant, enumClass, stream, elementInfo);
```


#### Parameters
&nbsp;<dl><dt>enumConstant</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />\[Missing <param name="enumConstant"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeEnumItem(System.Object,System.Type,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>enumClass</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />\[Missing <param name="enumClass"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeEnumItem(System.Object,System.Type,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeEnumItem(System.Object,System.Type,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>elementInfo</dt><dd>Type: <a href="T_GSF_ASN1_Coders_ElementInfo">GSF.ASN1.Coders.ElementInfo</a><br />\[Missing <param name="elementInfo"/> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeEnumItem(System.Object,System.Type,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.PER.PERAlignedEncoder.encodeEnumItem(System.Object,System.Type,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]

#### Implements
<a href="M_GSF_ASN1_Coders_IASN1TypesEncoder_encodeEnumItem">IASN1TypesEncoder.encodeEnumItem(Object, Type, Stream, ElementInfo)</a><br />

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_PER_PERAlignedEncoder">PERAlignedEncoder Class</a><br /><a href="N_GSF_ASN1_Coders_PER">GSF.ASN1.Coders.PER Namespace</a><br />
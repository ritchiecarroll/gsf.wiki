# Encoder.encodeSequenceField Method 
 

\[Missing <summary> documentation for "M:GSF.ASN1.Coders.Encoder.encodeSequenceField(System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders">GSF.ASN1.Coders</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeSequenceField(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> obj,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> fieldIdx,
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> field,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream,
	<a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> elementInfo
)
```

**VB**<br />
``` VB
Public Overridable Function encodeSequenceField ( 
	obj As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	fieldIdx As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	field As <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>,
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	elementInfo As <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> encodeSequenceField(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ obj, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> fieldIdx, 
	<a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a>^ field, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream, 
	<a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a>^ elementInfo
)
```

**F#**<br />
``` F#
abstract encodeSequenceField : 
        obj : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        fieldIdx : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        field : <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        elementInfo : <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override encodeSequenceField : 
        obj : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        fieldIdx : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        field : <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">PropertyInfo</a> * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        elementInfo : <a href="T_GSF_ASN1_Coders_ElementInfo">ElementInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function encodeSequenceField(obj, fieldIdx, field, stream, elementInfo);
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />\[Missing <param name="obj"/> documentation for "M:GSF.ASN1.Coders.Encoder.encodeSequenceField(System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>fieldIdx</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="fieldIdx"/> documentation for "M:GSF.ASN1.Coders.Encoder.encodeSequenceField(System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>field</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8z852kf5" target="_blank">System.Reflection.PropertyInfo</a><br />\[Missing <param name="field"/> documentation for "M:GSF.ASN1.Coders.Encoder.encodeSequenceField(System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.Encoder.encodeSequenceField(System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]</dd><dt>elementInfo</dt><dd>Type: <a href="T_GSF_ASN1_Coders_ElementInfo">GSF.ASN1.Coders.ElementInfo</a><br />\[Missing <param name="elementInfo"/> documentation for "M:GSF.ASN1.Coders.Encoder.encodeSequenceField(System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.ASN1.Coders.Encoder.encodeSequenceField(System.Object,System.Int32,System.Reflection.PropertyInfo,System.IO.Stream,GSF.ASN1.Coders.ElementInfo)"\]

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_Encoder">Encoder Class</a><br /><a href="N_GSF_ASN1_Coders">GSF.ASN1.Coders Namespace</a><br />
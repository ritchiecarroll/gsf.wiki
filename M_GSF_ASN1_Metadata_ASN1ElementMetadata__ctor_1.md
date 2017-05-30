# ASN1ElementMetadata Constructor (String, Boolean, Boolean, Boolean, Int32, Int32, Boolean)
 

Initializes a new instance of the <a href="T_GSF_ASN1_Metadata_ASN1ElementMetadata">ASN1ElementMetadata</a> class

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Metadata">GSF.ASN1.Metadata</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ASN1ElementMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isOptional,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> hasTag,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isImplicitTag,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> tagClass,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> tag,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> hasDefaultValue
)
```

**VB**<br />
``` VB
Public Sub New ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	isOptional As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	hasTag As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	isImplicitTag As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	tagClass As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	tag As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	hasDefaultValue As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
ASN1ElementMetadata(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isOptional, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> hasTag, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isImplicitTag, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> tagClass, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> tag, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> hasDefaultValue
)
```

**F#**<br />
``` F#
new : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        isOptional : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        hasTag : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        isImplicitTag : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        tagClass : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        tag : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        hasDefaultValue : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> ASN1ElementMetadata
```

**JavaScript**<br />
``` JavaScript
GSF.ASN1.Metadata.ASN1ElementMetadata = function(name, isOptional, hasTag, isImplicitTag, tagClass, tag, hasDefaultValue);
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="name"/> documentation for "M:GSF.ASN1.Metadata.ASN1ElementMetadata.#ctor(System.String,System.Boolean,System.Boolean,System.Boolean,System.Int32,System.Int32,System.Boolean)"\]</dd><dt>isOptional</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="isOptional"/> documentation for "M:GSF.ASN1.Metadata.ASN1ElementMetadata.#ctor(System.String,System.Boolean,System.Boolean,System.Boolean,System.Int32,System.Int32,System.Boolean)"\]</dd><dt>hasTag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="hasTag"/> documentation for "M:GSF.ASN1.Metadata.ASN1ElementMetadata.#ctor(System.String,System.Boolean,System.Boolean,System.Boolean,System.Int32,System.Int32,System.Boolean)"\]</dd><dt>isImplicitTag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="isImplicitTag"/> documentation for "M:GSF.ASN1.Metadata.ASN1ElementMetadata.#ctor(System.String,System.Boolean,System.Boolean,System.Boolean,System.Int32,System.Int32,System.Boolean)"\]</dd><dt>tagClass</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="tagClass"/> documentation for "M:GSF.ASN1.Metadata.ASN1ElementMetadata.#ctor(System.String,System.Boolean,System.Boolean,System.Boolean,System.Int32,System.Int32,System.Boolean)"\]</dd><dt>tag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="tag"/> documentation for "M:GSF.ASN1.Metadata.ASN1ElementMetadata.#ctor(System.String,System.Boolean,System.Boolean,System.Boolean,System.Int32,System.Int32,System.Boolean)"\]</dd><dt>hasDefaultValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="hasDefaultValue"/> documentation for "M:GSF.ASN1.Metadata.ASN1ElementMetadata.#ctor(System.String,System.Boolean,System.Boolean,System.Boolean,System.Int32,System.Int32,System.Boolean)"\]</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ASN1_Metadata_ASN1ElementMetadata">ASN1ElementMetadata Class</a><br /><a href="Overload_GSF_ASN1_Metadata_ASN1ElementMetadata__ctor">ASN1ElementMetadata Overload</a><br /><a href="N_GSF_ASN1_Metadata">GSF.ASN1.Metadata Namespace</a><br />
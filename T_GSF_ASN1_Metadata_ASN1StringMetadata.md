# ASN1StringMetadata Class
 

\[Missing <summary> documentation for "T:GSF.ASN1.Metadata.ASN1StringMetadata"\]


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_ASN1_Metadata_ASN1Metadata">GSF.ASN1.Metadata.ASN1Metadata</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_ASN1_Metadata_ASN1FieldMetadata">GSF.ASN1.Metadata.ASN1FieldMetadata</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.ASN1.Metadata.ASN1StringMetadata<br />
**Namespace:**&nbsp;<a href="N_GSF_ASN1_Metadata">GSF.ASN1.Metadata</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ASN1StringMetadata : <a href="T_GSF_ASN1_Metadata_ASN1FieldMetadata">ASN1FieldMetadata</a>
```

**VB**<br />
``` VB
Public Class ASN1StringMetadata
	Inherits <a href="T_GSF_ASN1_Metadata_ASN1FieldMetadata">ASN1FieldMetadata</a>
```

**C++**<br />
``` C++
public ref class ASN1StringMetadata : public <a href="T_GSF_ASN1_Metadata_ASN1FieldMetadata">ASN1FieldMetadata</a>
```

**F#**<br />
``` F#
type ASN1StringMetadata =  
    class
        inherit <a href="T_GSF_ASN1_Metadata_ASN1FieldMetadata">ASN1FieldMetadata</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ASN1.Metadata.ASN1StringMetadata = function();

Type.createClass(
	'GSF.ASN1.Metadata.ASN1StringMetadata',
	<a href="T_GSF_ASN1_Metadata_ASN1FieldMetadata">GSF.ASN1.Metadata.ASN1FieldMetadata</a>);
```

The ASN1StringMetadata type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Metadata_ASN1StringMetadata__ctor">ASN1StringMetadata()</a></td><td>
Initializes a new instance of the ASN1StringMetadata class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Metadata_ASN1StringMetadata__ctor_1">ASN1StringMetadata(ASN1String)</a></td><td>
Initializes a new instance of the ASN1StringMetadata class</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Metadata_ASN1StringMetadata__ctor_2">ASN1StringMetadata(String, Boolean, Int32)</a></td><td>
Initializes a new instance of the ASN1StringMetadata class</td></tr></table>&nbsp;
<a href="#asn1stringmetadata-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ASN1_Metadata_ASN1StringMetadata_IsUCS">IsUCS</a></td><td /></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ASN1_Metadata_ASN1Metadata_Name">Name</a></td><td> (Inherited from <a href="T_GSF_ASN1_Metadata_ASN1Metadata">ASN1Metadata</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ASN1_Metadata_ASN1StringMetadata_StringType">StringType</a></td><td /></tr></table>&nbsp;
<a href="#asn1stringmetadata-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Metadata_ASN1StringMetadata_decode">decode</a></td><td> (Overrides <a href="M_GSF_ASN1_Metadata_ASN1Metadata_decode">ASN1Metadata.decode(IASN1TypesDecoder, DecodedObject(Object), Type, ElementInfo, Stream)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Metadata_ASN1StringMetadata_encode">encode</a></td><td> (Overrides <a href="M_GSF_ASN1_Metadata_ASN1Metadata_encode">ASN1Metadata.encode(IASN1TypesEncoder, Object, Stream, ElementInfo)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ASN1_Metadata_ASN1StringMetadata_setParentAnnotated">setParentAnnotated</a></td><td> (Overrides <a href="M_GSF_ASN1_Metadata_ASN1Metadata_setParentAnnotated">ASN1Metadata.setParentAnnotated(ICustomAttributeProvider)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#asn1stringmetadata-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#asn1stringmetadata-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ASN1_Metadata">GSF.ASN1.Metadata Namespace</a><br />
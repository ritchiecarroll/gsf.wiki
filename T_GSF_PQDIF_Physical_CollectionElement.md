# CollectionElement Class
 

Represents an <a href="T_GSF_PQDIF_Physical_Element">Element</a> which is a collection of other elements. Collection elements are part of the physical structure of a PQDIF file. They exist within the body of a <a href="T_GSF_PQDIF_Physical_Record">Record</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_PQDIF_Physical_Element">GSF.PQDIF.Physical.Element</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.PQDIF.Physical.CollectionElement<br />
**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class CollectionElement : <a href="T_GSF_PQDIF_Physical_Element">Element</a>
```

**VB**<br />
``` VB
Public Class CollectionElement
	Inherits <a href="T_GSF_PQDIF_Physical_Element">Element</a>
```

**C++**<br />
``` C++
public ref class CollectionElement : public <a href="T_GSF_PQDIF_Physical_Element">Element</a>
```

**F#**<br />
``` F#
type CollectionElement =  
    class
        inherit <a href="T_GSF_PQDIF_Physical_Element">Element</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Physical.CollectionElement = function();

Type.createClass(
	'GSF.PQDIF.Physical.CollectionElement',
	<a href="T_GSF_PQDIF_Physical_Element">GSF.PQDIF.Physical.Element</a>);
```

The CollectionElement type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_CollectionElement__ctor">CollectionElement</a></td><td>
Creates a new instance of the CollectionElement class.</td></tr></table>&nbsp;
<a href="#collectionelement-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_CollectionElement_Elements">Elements</a></td><td>
Gets a list of the element in this collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_CollectionElement_ReadSize">ReadSize</a></td><td>
Gets or sets the size that the file says the collection is. This may differ from the actual size if, upon parsing the file the end of file is reached before the collection becomes as large as the read size.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_CollectionElement_Size">Size</a></td><td>
Gets or sets the number of elements in the collection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_Element_TagOfElement">TagOfElement</a></td><td>
Gets or sets the tag which identifies the element.
 (Inherited from <a href="T_GSF_PQDIF_Physical_Element">Element</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_CollectionElement_TypeOfElement">TypeOfElement</a></td><td>
Gets the type of the element. Returns <a href="T_GSF_PQDIF_Physical_ElementType">Collection</a>.
 (Overrides <a href="P_GSF_PQDIF_Physical_Element_TypeOfElement">Element.TypeOfElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_Element_TypeOfValue">TypeOfValue</a></td><td>
Gets or sets the physical type of the value or values contained by the element.
 (Inherited from <a href="T_GSF_PQDIF_Physical_Element">Element</a>.)</td></tr></table>&nbsp;
<a href="#collectionelement-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_CollectionElement_AddElement">AddElement</a></td><td>
Adds the given element to the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_CollectionElement_GetCollectionByTag">GetCollectionByTag</a></td><td>
Gets the element whose tag matches the one given as a parameter, type cast to CollectionElement.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_CollectionElement_GetElementsByTag">GetElementsByTag</a></td><td>
Gets the elements whose tag matches the one given as a parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_CollectionElement_GetScalarByTag">GetScalarByTag</a></td><td>
Gets the element whose tag matches the one given as a parameter, type cast to <a href="T_GSF_PQDIF_Physical_ScalarElement">ScalarElement</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_CollectionElement_GetVectorByTag">GetVectorByTag</a></td><td>
Gets the element whose tag matches the one given as a parameter, type cast to <a href="T_GSF_PQDIF_Physical_VectorElement">VectorElement</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_CollectionElement_RemoveElement">RemoveElement</a></td><td>
Removes the given element from the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_CollectionElement_RemoveElementsByTag">RemoveElementsByTag</a></td><td>
Removes all elements identified by the given tag from the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_CollectionElement_ToString">ToString</a></td><td>
Returns a string that represents the collection.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#collectionelement-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#collectionelement-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />
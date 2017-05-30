# Element Class
 

Base class for elements. Elements are part of the physical structure of a PQDIF file. They exist within the body of a <a href="T_GSF_PQDIF_Physical_Record">Record</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PQDIF.Physical.Element<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PQDIF_Physical_CollectionElement">GSF.PQDIF.Physical.CollectionElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PQDIF_Physical_ErrorElement">GSF.PQDIF.Physical.ErrorElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PQDIF_Physical_ScalarElement">GSF.PQDIF.Physical.ScalarElement</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PQDIF_Physical_VectorElement">GSF.PQDIF.Physical.VectorElement</a><br />
**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class Element
```

**VB**<br />
``` VB
Public MustInherit Class Element
```

**C++**<br />
``` C++
public ref class Element abstract
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type Element =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Physical.Element = function();

Type.createClass(
	'GSF.PQDIF.Physical.Element');
```

The Element type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PQDIF_Physical_Element__ctor">Element</a></td><td>
Initializes a new instance of the Element class</td></tr></table>&nbsp;
<a href="#element-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_Element_TagOfElement">TagOfElement</a></td><td>
Gets or sets the tag which identifies the element.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_Element_TypeOfElement">TypeOfElement</a></td><td>
Gets the type of the element. The element can be a <a href="T_GSF_PQDIF_Physical_ScalarElement">ScalarElement</a>, a <a href="T_GSF_PQDIF_Physical_VectorElement">VectorElement</a>, or a <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_Element_TypeOfValue">TypeOfValue</a></td><td>
Gets or sets the physical type of the value or values contained by the element.</td></tr></table>&nbsp;
<a href="#element-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#element-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#element-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />
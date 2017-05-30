# VectorElement Class
 

Represents an <a href="T_GSF_PQDIF_Physical_Element">Element</a> which is a collection of values in a PQDIF file. Vector elements are part of the physical structure of a PQDIF file. They exist within the body of a <a href="T_GSF_PQDIF_Physical_Record">Record</a> (contained by a <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a>).


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_PQDIF_Physical_Element">GSF.PQDIF.Physical.Element</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.PQDIF.Physical.VectorElement<br />
**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class VectorElement : <a href="T_GSF_PQDIF_Physical_Element">Element</a>
```

**VB**<br />
``` VB
Public Class VectorElement
	Inherits <a href="T_GSF_PQDIF_Physical_Element">Element</a>
```

**C++**<br />
``` C++
public ref class VectorElement : public <a href="T_GSF_PQDIF_Physical_Element">Element</a>
```

**F#**<br />
``` F#
type VectorElement =  
    class
        inherit <a href="T_GSF_PQDIF_Physical_Element">Element</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Physical.VectorElement = function();

Type.createClass(
	'GSF.PQDIF.Physical.VectorElement',
	<a href="T_GSF_PQDIF_Physical_Element">GSF.PQDIF.Physical.Element</a>);
```

The VectorElement type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement__ctor">VectorElement</a></td><td>
Initializes a new instance of the VectorElement class</td></tr></table>&nbsp;
<a href="#vectorelement-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_VectorElement_Size">Size</a></td><td>
Gets or sets the number of values in the vector.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_Element_TagOfElement">TagOfElement</a></td><td>
Gets or sets the tag which identifies the element.
 (Inherited from <a href="T_GSF_PQDIF_Physical_Element">Element</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_VectorElement_TypeOfElement">TypeOfElement</a></td><td>
Gets the type of the element. Returns <a href="T_GSF_PQDIF_Physical_ElementType">Vector</a>.
 (Overrides <a href="P_GSF_PQDIF_Physical_Element_TypeOfElement">Element.TypeOfElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_VectorElement_TypeOfValue">TypeOfValue</a></td><td>
Gets or sets the physical type of the value or values contained by the element.
 (Overrides <a href="P_GSF_PQDIF_Physical_Element_TypeOfValue">Element.TypeOfValue</a>.)</td></tr></table>&nbsp;
<a href="#vectorelement-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_Get">Get</a></td><td>
Gets the value at the given index as the physical type defined by <a href="P_GSF_PQDIF_Physical_VectorElement_TypeOfValue">TypeOfValue</a> and returns it as a generic <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_GetGuid">GetGuid</a></td><td>
Gets the value in this vector as a globally unique identifier.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_GetInt1">GetInt1</a></td><td>
Gets a value in this vector as an 8-bit signed integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_GetInt2">GetInt2</a></td><td>
Gets a value in this vector as a 16-bit signed integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_GetInt4">GetInt4</a></td><td>
Gets a value in this vector as a 32-bit signed integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_GetReal4">GetReal4</a></td><td>
Gets a value in this vector as a 32-bit floating point number.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_GetReal8">GetReal8</a></td><td>
Gets a value in this vector as a 64-bit floating point number.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_GetTimestamp">GetTimestamp</a></td><td>
Gets a value in this vector as a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_GetUInt1">GetUInt1</a></td><td>
Gets a value in this vector as an 8-bit unsigned integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_GetUInt2">GetUInt2</a></td><td>
Gets a value in this vector as a 16-bit unsigned integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_GetUInt4">GetUInt4</a></td><td>
Gets a value in this vector as a 32-bit unsigned integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_GetValues">GetValues</a></td><td>
Gets the raw bytes of the values contained by this vector.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_Set">Set</a></td><td>
Sets the value at the given index as the physical type defined by <a href="P_GSF_PQDIF_Physical_VectorElement_TypeOfValue">TypeOfValue</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_SetGuid">SetGuid</a></td><td>
Sets the value in this vector as a globally unique identifier.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_SetInt1">SetInt1</a></td><td>
Sets a value in this vector as an 8-bit signed integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_SetInt2">SetInt2</a></td><td>
Sets a value in this vector as a 16-bit signed integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_SetInt4">SetInt4</a></td><td>
Sets a value in this vector as a 32-bit signed integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_SetReal4">SetReal4</a></td><td>
Sets a value in this vector as a 32-bit floating point number.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_SetReal8">SetReal8</a></td><td>
Sets a value in this vector as a 64-bit floating point number.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_SetTimestamp">SetTimestamp</a></td><td>
Sets a value in this vector as a <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_SetUInt1">SetUInt1</a></td><td>
Sets a value in this vector as an 8-bit unsigned integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_SetUInt2">SetUInt2</a></td><td>
Sets a value in this vector as a 16-bit unsigned integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_SetUInt4">SetUInt4</a></td><td>
Sets a value in this vector as a 32-bit unsigned integer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_SetValues">SetValues</a></td><td>
Sets the raw bytes of the values contained by this vector.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_VectorElement_ToString">ToString</a></td><td>
Returns a string representation of this vector.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#vectorelement-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#vectorelement-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />
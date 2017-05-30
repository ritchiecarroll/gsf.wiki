# ErrorElement Class
 

Represents an <a href="T_GSF_PQDIF_Physical_Element">Element</a> that the parser ran into an exception while trying to parse.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_PQDIF_Physical_Element">GSF.PQDIF.Physical.Element</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.PQDIF.Physical.ErrorElement<br />
**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ErrorElement : <a href="T_GSF_PQDIF_Physical_Element">Element</a>
```

**VB**<br />
``` VB
Public Class ErrorElement
	Inherits <a href="T_GSF_PQDIF_Physical_Element">Element</a>
```

**C++**<br />
``` C++
public ref class ErrorElement : public <a href="T_GSF_PQDIF_Physical_Element">Element</a>
```

**F#**<br />
``` F#
type ErrorElement =  
    class
        inherit <a href="T_GSF_PQDIF_Physical_Element">Element</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Physical.ErrorElement = function();

Type.createClass(
	'GSF.PQDIF.Physical.ErrorElement',
	<a href="T_GSF_PQDIF_Physical_Element">GSF.PQDIF.Physical.Element</a>);
```

The ErrorElement type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_ErrorElement__ctor_1">ErrorElement(Exception)</a></td><td>
Creates a new instance of the ErrorElement class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Physical_ErrorElement__ctor">ErrorElement(ElementType, Exception)</a></td><td>
Creates a new instance of the ErrorElement class.</td></tr></table>&nbsp;
<a href="#errorelement-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_ErrorElement_Exception">Exception</a></td><td>
Gets the exception that the <a href="T_GSF_PQDIF_Physical_PhysicalParser">PhysicalParser</a> ran into while trying to parse the <a href="T_GSF_PQDIF_Physical_Element">Element</a></td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_Element_TagOfElement">TagOfElement</a></td><td>
Gets or sets the tag which identifies the element.
 (Inherited from <a href="T_GSF_PQDIF_Physical_Element">Element</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_ErrorElement_TypeOfElement">TypeOfElement</a></td><td>
Gets the type of <a href="T_GSF_PQDIF_Physical_Element">Element</a> it is.
 (Overrides <a href="P_GSF_PQDIF_Physical_Element_TypeOfElement">Element.TypeOfElement</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Physical_Element_TypeOfValue">TypeOfValue</a></td><td>
Gets or sets the physical type of the value or values contained by the element.
 (Inherited from <a href="T_GSF_PQDIF_Physical_Element">Element</a>.)</td></tr></table>&nbsp;
<a href="#errorelement-class">Back to Top</a>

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
<a href="#errorelement-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#errorelement-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />
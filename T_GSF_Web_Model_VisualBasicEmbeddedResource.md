# VisualBasicEmbeddedResource Class
 

Defines a Visual Basic based language constraint for embedded resources.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Web_Model_LanguageConstraint">GSF.Web.Model.LanguageConstraint</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Web_Model_VisualBasic">GSF.Web.Model.VisualBasic</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Model.VisualBasicEmbeddedResource<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class VisualBasicEmbeddedResource : <a href="T_GSF_Web_Model_VisualBasic">VisualBasic</a>
```

**VB**<br />
``` VB
Public Class VisualBasicEmbeddedResource
	Inherits <a href="T_GSF_Web_Model_VisualBasic">VisualBasic</a>
```

**C++**<br />
``` C++
public ref class VisualBasicEmbeddedResource : public <a href="T_GSF_Web_Model_VisualBasic">VisualBasic</a>
```

**F#**<br />
``` F#
type VisualBasicEmbeddedResource =  
    class
        inherit <a href="T_GSF_Web_Model_VisualBasic">VisualBasic</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Model.VisualBasicEmbeddedResource = function();

Type.createClass(
	'GSF.Web.Model.VisualBasicEmbeddedResource',
	<a href="T_GSF_Web_Model_VisualBasic">GSF.Web.Model.VisualBasic</a>);
```

The VisualBasicEmbeddedResource type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_VisualBasicEmbeddedResource__ctor">VisualBasicEmbeddedResource</a></td><td>
Initializes a new instance of the VisualBasicEmbeddedResource class</td></tr></table>&nbsp;
<a href="#visualbasicembeddedresource-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_VisualBasicEmbeddedResource_ResolutionMode">ResolutionMode</a></td><td>
Gets resolution mode for <a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine(TLanguage)</a> views - embedded resources.
 (Overrides <a href="P_GSF_Web_Model_LanguageConstraint_ResolutionMode">LanguageConstraint.ResolutionMode</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_VisualBasic_TargetLanguage">TargetLanguage</a></td><td>
Gets target language for the <a href="T_GSF_Web_Model_LanguageConstraint">LanguageConstraint</a> implementation - Visual Basic.
 (Inherited from <a href="T_GSF_Web_Model_VisualBasic">VisualBasic</a>.)</td></tr></table>&nbsp;
<a href="#visualbasicembeddedresource-class">Back to Top</a>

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
<a href="#visualbasicembeddedresource-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#visualbasicembeddedresource-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />
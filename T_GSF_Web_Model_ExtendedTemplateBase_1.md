# ExtendedTemplateBase(*T*) Class
 

Represents an extended RazorEngine modeled template base with helper functions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;TemplateBase<br />&nbsp;&nbsp;&nbsp;&nbsp;TemplateBase(*T*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Model.ExtendedTemplateBase(T)<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class ExtendedTemplateBase<T> : TemplateBase<T>

```

**VB**<br />
``` VB
Public MustInherit Class ExtendedTemplateBase(Of T)
	Inherits TemplateBase(Of T)
```

**C++**<br />
``` C++
generic<typename T>
public ref class ExtendedTemplateBase abstract : public TemplateBase<T>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ExtendedTemplateBase<'T> =  
    class
        inherit TemplateBase<'T>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:GSF.Web.Model.ExtendedTemplateBase`1"\]</dd></dl>&nbsp;
The ExtendedTemplateBase(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Model_ExtendedTemplateBase_1__ctor">ExtendedTemplateBase(T)</a></td><td>
Creates a new <a href="T_GSF_Web_Model_ExtendedTemplateBase">ExtendedTemplateBase</a>.</td></tr></table>&nbsp;
<a href="#extendedtemplatebase(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>CurrentWriter</td><td>
Gets the current writer.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td>HasDynamicModel</td><td>
Determines whether this template has a dynamic model.
 (Inherited from TemplateBase(*T*).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_ExtendedTemplateBase_1_Html">Html</a></td><td>
Gets HTML based helper functions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>InternalTemplateService</td><td>
Gets or sets the template service.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Layout</td><td>
Gets or sets the layout template name.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Model</td><td>
Gets or sets the model.
 (Inherited from TemplateBase(*T*).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Razor</td><td>
Gets or sets the current IRazorEngineService instance.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>RazorEngine</td><td> **Obsolete. **
Gets or sets the current IRazorEngineService instance.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>TemplateService</td><td> **Obsolete. **
Gets or sets the template service.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_ExtendedTemplateBase_1_Url">Url</a></td><td>
Gets URL based helper functions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>ViewBag</td><td>
Gets the viewbag that allows sharing state between layout and child templates.
 (Inherited from TemplateBase.)</td></tr></table>&nbsp;
<a href="#extendedtemplatebase(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>DefineSection</td><td>
Defines a section that can written out to a layout.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Execute</td><td>
Executes the compiled template.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Include(String)</td><td>
Includes the template with the specified name, uses the current model and model-type.
 (Inherited from TemplateBase(*T*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Include(String, Object)</td><td>
Includes the template with the specified name.
 (Inherited from TemplateBase(*T*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Include(String, Object, Type)</td><td>
Includes the template with the specified name.
 (Inherited from TemplateBase(*T*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>IsSectionDefined</td><td>
Determines if the section with the specified name has been defined.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Raw</td><td>
Returns the specified string as a raw string. This will ensure it is not encoded.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RenderBody</td><td>
Renders the body of the template.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RenderSection</td><td>
Renders the section with the specified name.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>ResolveLayout</td><td>
Resolves the layout template.
 (Inherited from TemplateBase(*T*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ResolveUrl</td><td>
Resolves the specified path
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>SetData</td><td>
Set the data for this template.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>SetModel</td><td>
Set the model.
 (Inherited from TemplateBase(*T*).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Write(Object)</td><td>
Writes the specified object to the result.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Write(TemplateWriter)</td><td>
Writes the specified template helper result.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>WriteAttribute</td><td>
Writes an attribute to the result.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>WriteAttributeTo</td><td>
Writes an attribute to the specified <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a>.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>WriteLiteral</td><td>
Writes the specified string to the result.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>WriteLiteralTo</td><td>
Writes a string literal to the specified <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a>.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>WriteTo(TextWriter, Object)</td><td>
Writes the specified object to the specified <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a>.
 (Inherited from TemplateBase.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>WriteTo(TextWriter, TemplateWriter)</td><td>
Writes the specfied template helper result to the specified writer.
 (Inherited from TemplateBase.)</td></tr></table>&nbsp;
<a href="#extendedtemplatebase(*t*)-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")</td><td>_context</td><td>
The current context, filled when we are currently writing a template instance.
 (Inherited from TemplateBase.)</td></tr></table>&nbsp;
<a href="#extendedtemplatebase(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#extendedtemplatebase(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />
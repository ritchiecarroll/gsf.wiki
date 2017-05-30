# RazorEngine(*TLanguage*) Class
 

Defines a Razor engine instance for the specified *TLanguage* constraint.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Web.Model.RazorEngine(TLanguage)<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class RazorEngine<TLanguage> : <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>, 
	IRazorEngineService, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
where TLanguage : new(), <a href="T_GSF_Web_Model_LanguageConstraint">LanguageConstraint</a>

```

**VB**<br />
``` VB
Public Class RazorEngine(Of TLanguage As {New, <a href="T_GSF_Web_Model_LanguageConstraint">LanguageConstraint</a>})
	Implements <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>, IRazorEngineService, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
generic<typename TLanguage>
where TLanguage : gcnew(), <a href="T_GSF_Web_Model_LanguageConstraint">LanguageConstraint</a>
public ref class RazorEngine : <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>, 
	IRazorEngineService, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type RazorEngine<'TLanguage when 'TLanguage : new() and <a href="T_GSF_Web_Model_LanguageConstraint">LanguageConstraint</a>> =  
    class
        interface <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>
        interface IRazorEngineService
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TLanguage</dt><dd><a href="T_GSF_Web_Model_LanguageConstraint">LanguageConstraint</a> for the Razor engine.</dd></dl>&nbsp;
The RazorEngine(TLanguage) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_RazorEngine_1__ctor">RazorEngine(TLanguage)</a></td><td>
Creates a new RazorEngine(TLanguage) instance.</td></tr></table>&nbsp;
<a href="#razorengine(*tlanguage*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Web_Model_RazorEngine_1_Default">Default</a></td><td>
Gets default configured razor engine instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_RazorEngine_1_EngineService">EngineService</a></td><td>
Gets the IRazorEngineService instance used by the RazorEngine(TLanguage).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_RazorEngine_1_TemplatePath">TemplatePath</a></td><td>
Gets the template path defined for this RazorEngine(TLanguage).</td></tr></table>&nbsp;
<a href="#razorengine(*tlanguage*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_RazorEngine_1_AddTemplate">AddTemplate</a></td><td>
Adds a given template to the template manager as dynamic template.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_RazorEngine_1_Compile">Compile</a></td><td>
Compiles the specified template and caches it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_RazorEngine_1_Dispose">Dispose()</a></td><td>
Releases all the resources used by the RazorEngine(TLanguage) object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Model_RazorEngine_1_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the RazorEngine(TLanguage) object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Web_Model_RazorEngine_1_GetConfiguredEngine">GetConfiguredEngine</a></td><td>
Gets a shared RazorEngine(TLanguage) instance created based on configured template path defined in the specified *settingsCategory*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_RazorEngine_1_GetKey">GetKey</a></td><td>
Gets a given key from the ITemplateManager implementation. See GetKey(String, ResolveType, ITemplateKey).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_RazorEngine_1_IsTemplateCached">IsTemplateCached</a></td><td>
Checks if a given template is already cached.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_RazorEngine_1_PreCompile">PreCompile</a></td><td>
Kicks off a task to pre-compile Razor templates.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_RazorEngine_1_Run">Run</a></td><td>
Runs the given cached template.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_RazorEngine_1_RunCompile">RunCompile</a></td><td>
Runs the given cached template. When the cache does not contain the template it will be compiled and cached beforehand.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#razorengine(*tlanguage*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#razorengine(*tlanguage*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />
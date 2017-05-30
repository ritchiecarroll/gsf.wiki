# PublisherTypeDefinition Class
 

Contains all of the metadata associated with a <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> that will be serialized to the disk.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Diagnostics.PublisherTypeDefinition<br />
**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public sealed class PublisherTypeDefinition : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><PublisherTypeDefinition>
```

**VB**<br />
``` VB
Public NotInheritable Class PublisherTypeDefinition
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of PublisherTypeDefinition)
```

**C++**<br />
``` C++
public ref class PublisherTypeDefinition sealed : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><PublisherTypeDefinition^>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type PublisherTypeDefinition =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><PublisherTypeDefinition>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.PublisherTypeDefinition = function();

Type.createClass(
	'GSF.Diagnostics.PublisherTypeDefinition',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>);
```

The PublisherTypeDefinition type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PublisherTypeDefinition__ctor">PublisherTypeDefinition(Stream)</a></td><td>
Loads a log messages from the supplied stream</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PublisherTypeDefinition__ctor_1">PublisherTypeDefinition(Type)</a></td><td>
Creates a PublisherTypeDefinition by looking it up from .</td></tr></table>&nbsp;
<a href="#publishertypedefinition-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PublisherTypeDefinition_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PublisherTypeDefinition_Equals">Equals(PublisherTypeDefinition)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PublisherTypeDefinition_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PublisherTypeDefinition_Save">Save</a></td><td>
Writes the log data to the stream</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PublisherTypeDefinition_ToString">ToString</a></td><td>
Returns a string that represents the current object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#publishertypedefinition-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_PublisherTypeDefinition_AssemblyName">AssemblyName</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a> associated with <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a> that generated the message.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_PublisherTypeDefinition_AssemblyVersion">AssemblyVersion</a></td><td>
Gets the version number of the <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a> that this <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a>'s type belongs to.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_PublisherTypeDefinition_RelatedTypes">RelatedTypes</a></td><td>
All related types such as interfaces/parent classes for the current type.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_PublisherTypeDefinition_TypeName">TypeName</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> associated with <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a> that generated the message.</td></tr></table>&nbsp;
<a href="#publishertypedefinition-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#publishertypedefinition-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />
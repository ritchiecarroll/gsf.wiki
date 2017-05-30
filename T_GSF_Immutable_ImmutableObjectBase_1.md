# ImmutableObjectBase(*T*) Class
 

Represents an object that can be configured as read only and thus made immutable. The origional contents of this class will not be editable once <a href="P_GSF_Immutable_ImmutableObjectBase_1_IsReadOnly">IsReadOnly</a> is set to true. In order to modify the contest of this object, a clone of the object must be created with <a href="M_GSF_Immutable_ImmutableObjectBase_1_CloneEditable">CloneEditable()</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Immutable.ImmutableObjectBase(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Immutable_ImmutableArray_1">GSF.Immutable.ImmutableArray(T)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Immutable_ImmutableDictionary_2">GSF.Immutable.ImmutableDictionary(TKey, TValue)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Immutable_ImmutableList_1">GSF.Immutable.ImmutableList(T)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Immutable_ImmutableObjectAutoBase_1">GSF.Immutable.ImmutableObjectAutoBase(T)</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Immutable">GSF.Immutable</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class ImmutableObjectBase<T> : <a href="T_GSF_Immutable_IImmutableObject_1">IImmutableObject</a><T>, 
	<a href="T_GSF_Immutable_IImmutableObject">IImmutableObject</a>, <a href="http://msdn2.microsoft.com/en-us/library/hdf3zaf2" target="_blank">ICloneable</a>
where T : ImmutableObjectBase<T>

```

**VB**<br />
``` VB
Public MustInherit Class ImmutableObjectBase(Of T As ImmutableObjectBase(Of T))
	Implements <a href="T_GSF_Immutable_IImmutableObject_1">IImmutableObject</a>(Of T), <a href="T_GSF_Immutable_IImmutableObject">IImmutableObject</a>, <a href="http://msdn2.microsoft.com/en-us/library/hdf3zaf2" target="_blank">ICloneable</a>
```

**C++**<br />
``` C++
generic<typename T>
where T : ImmutableObjectBase<T>
public ref class ImmutableObjectBase abstract : <a href="T_GSF_Immutable_IImmutableObject_1">IImmutableObject</a><T>, 
	<a href="T_GSF_Immutable_IImmutableObject">IImmutableObject</a>, <a href="http://msdn2.microsoft.com/en-us/library/hdf3zaf2" target="_blank">ICloneable</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ImmutableObjectBase<'T when 'T : ImmutableObjectBase<'T>> =  
    class
        interface <a href="T_GSF_Immutable_IImmutableObject_1">IImmutableObject</a><'T>
        interface <a href="T_GSF_Immutable_IImmutableObject">IImmutableObject</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/hdf3zaf2" target="_blank">ICloneable</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>&nbsp;
The ImmutableObjectBase(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Immutable_ImmutableObjectBase_1__ctor">ImmutableObjectBase(T)</a></td><td>
Initializes a new instance of the ImmutableObjectBase(T) class</td></tr></table>&nbsp;
<a href="#immutableobjectbase(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Immutable_ImmutableObjectBase_1_IsReadOnly">IsReadOnly</a></td><td>
Gets/Sets if this class is immutable and thus read only. Once setting to readonly, the class becomes immutable.</td></tr></table>&nbsp;
<a href="#immutableobjectbase(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Immutable_ImmutableObjectBase_1_Clone">Clone</a></td><td>
Returns a clone of this class. If the class is marked as readonly, it returns the current instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Immutable_ImmutableObjectBase_1_CloneEditable">CloneEditable</a></td><td>
Creates a clone of this class that is editable. A clone is always created, even if this class is already editable.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Immutable_ImmutableObjectBase_1_CloneMembersAsEditable">CloneMembersAsEditable</a></td><td>
Request that member fields be cloned and marked as editable.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Immutable_ImmutableObjectBase_1_CloneReadonly">CloneReadonly</a></td><td>
Makes a readonly clone of the object. If the class is currently marked as readonly, the current instance is returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Immutable_ImmutableObjectBase_1_SetMembersAsReadOnly">SetMembersAsReadOnly</a></td><td>
Requests that member fields be set to readonly.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Immutable_ImmutableObjectBase_1_TestForEditable">TestForEditable</a></td><td>
Test if the class has been marked as readonly. Throws an exception if editing cannot occur.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#immutableobjectbase(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#immutableobjectbase(*t*)-class">Back to Top</a>

## Remarks
For a classes that implement this, all setters should call <a href="M_GSF_Immutable_ImmutableObjectBase_1_TestForEditable">TestForEditable()</a> before setting the value.

## See Also


#### Reference
<a href="N_GSF_Immutable">GSF.Immutable Namespace</a><br />
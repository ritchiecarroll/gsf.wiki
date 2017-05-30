# Trackable(*T*) Class
 

Represents the change history for a property.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Trackable(T)<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class Trackable<T> : <a href="T_GSF_ITrackable">ITrackable</a>, <a href="http://msdn2.microsoft.com/en-us/library/yxf162xd" target="_blank">IChangeTracking</a>

```

**VB**<br />
``` VB
Public Class Trackable(Of T)
	Implements <a href="T_GSF_ITrackable">ITrackable</a>, <a href="http://msdn2.microsoft.com/en-us/library/yxf162xd" target="_blank">IChangeTracking</a>
```

**C++**<br />
``` C++
generic<typename T>
public ref class Trackable : <a href="T_GSF_ITrackable">ITrackable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/yxf162xd" target="_blank">IChangeTracking</a>
```

**F#**<br />
``` F#
type Trackable<'T> =  
    class
        interface <a href="T_GSF_ITrackable">ITrackable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/yxf162xd" target="_blank">IChangeTracking</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:GSF.Trackable`1"\]</dd></dl>&nbsp;
The Trackable(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Trackable_1__ctor">Trackable(T)(String, Boolean)</a></td><td>
Creates a new instance of the Trackable(T) class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Trackable_1__ctor_1">Trackable(T)(String, T, Boolean)</a></td><td>
Creates a new instance of the Trackable(T) class.</td></tr></table>&nbsp;
<a href="#trackable(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Trackable_1_ChangeList">ChangeList</a></td><td>
Gets the list of changes to the property's value, starting from its original value and up to the current value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Trackable_1_CurrentValue">CurrentValue</a></td><td>
Gets or sets the current value after all changes have been applied to the property.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Trackable_1_IsChanged">IsChanged</a></td><td>
Gets a value to indicate whether the property's value has been changed since the last time the current value was committed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Trackable_1_OriginalValue">OriginalValue</a></td><td>
Gets the original value before the first change was made to the property.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Trackable_1_PropertyName">PropertyName</a></td><td>
Gets the name of the property being tracked.</td></tr></table>&nbsp;
<a href="#trackable(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Trackable_1_AcceptChanges">AcceptChanges</a></td><td>
Erases all history in the change list and commits the current value as the new original value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Trackable_1_Reset">Reset</a></td><td>
Erases all history in the change list and sets the original value back to its initial value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Trackable_1_Revert">Revert</a></td><td>
Erases all history in the change list and reverts to the original value before the changes were made.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Trackable_1_SetCurrentValue">SetCurrentValue</a></td><td>
Sets the current value of the property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Trackable_1_ToString">ToString</a></td><td>
Returns a string that represents the current value.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#trackable(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#trackable(*t*)-class">Back to Top</a>

## Remarks

This class is primarily designed to track changes to the property of an object, as in the following example.

```
public class MyClass
{
    private Trackable<string> m_trackableText = new Trackable<string>(nameof(Text), true);

    public string Text
    {
        get
        {
            return m_trackableText.CurrentValue;
        }
        set
        {
            m_trackableText.CurrentValue = value;
        }
    }
}
```


## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />
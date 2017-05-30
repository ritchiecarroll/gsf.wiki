# NullableWeakReference Class
 

A <a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">WeakReference</a> implementation that can have the <a href="P_GSF_NullableWeakReference_Target">Target</a> object set to null. Natively, setting <a href="http://msdn2.microsoft.com/en-us/library/bscw43c9" target="_blank">Target</a> to null will throw an <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a>,


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">System.WeakReference</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.NullableWeakReference<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Threading_WeakAction">GSF.Threading.WeakAction</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Threading_WeakAction_1">GSF.Threading.WeakAction(T)</a><br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class NullableWeakReference : <a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">WeakReference</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class NullableWeakReference
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">WeakReference</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class NullableWeakReference : public <a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">WeakReference</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type NullableWeakReference =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">WeakReference</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.NullableWeakReference = function();

Type.createClass(
	'GSF.NullableWeakReference',
	<a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">WeakReference</a>);
```

The NullableWeakReference type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_NullableWeakReference__ctor">NullableWeakReference</a></td><td>
Creates a NullableWeakReference</td></tr></table>&nbsp;
<a href="#nullableweakreference-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_NullableWeakReference_IsAlive">IsAlive</a></td><td>
Gets an indication whether the object referenced by the current NullableWeakReference object has been cleared or garbage collected.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4a2wx9sd" target="_blank">WeakReference.IsAlive</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_NullableWeakReference_Target">Target</a></td><td>
Gets the object (the target) referenced by the current NullableWeakReference object. Set will only accept null.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bscw43c9" target="_blank">WeakReference.Target</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/96zx8cyb" target="_blank">TrackResurrection</a></td><td>
Gets an indication whether the object referenced by the current <a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">WeakReference</a> object is tracked after it is finalized.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">WeakReference</a>.)</td></tr></table>&nbsp;
<a href="#nullableweakreference-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_NullableWeakReference_Clear">Clear</a></td><td>
Sets <a href="P_GSF_NullableWeakReference_Target">Target</a> to null so subsequent calls to <a href="P_GSF_NullableWeakReference_Target">Target</a> returns null</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/0zxx77hk" target="_blank">Finalize</a></td><td>
Discards the reference to the target represented by the current <a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">WeakReference</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">WeakReference</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k14hsks0" target="_blank">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> object with all the data needed to serialize the current <a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">WeakReference</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/hbh8w2zd" target="_blank">WeakReference</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#nullableweakreference-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#nullableweakreference-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />
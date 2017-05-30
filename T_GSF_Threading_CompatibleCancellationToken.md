# CompatibleCancellationToken Class
 

Represents a compatible implementation of the <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a> interface that interoperates with the <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> and can be used to cancel an asynchronous operation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Threading.CompatibleCancellationToken<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class CompatibleCancellationToken : <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a>
```

**VB**<br />
``` VB
Public Class CompatibleCancellationToken
	Implements <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a>
```

**C++**<br />
``` C++
public ref class CompatibleCancellationToken : <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a>
```

**F#**<br />
``` F#
type CompatibleCancellationToken =  
    class
        interface <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.CompatibleCancellationToken = function();

Type.createClass(
	'GSF.Threading.CompatibleCancellationToken',
	null,
	<a href="T_GSF_Threading_ICancellationToken">GSF.Threading.ICancellationToken</a>);
```

The CompatibleCancellationToken type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_CompatibleCancellationToken__ctor_1">CompatibleCancellationToken(CancellationToken)</a></td><td>
Creates a CompatibleCancellationToken based on an existing system cancellation token.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_CompatibleCancellationToken__ctor_2">CompatibleCancellationToken(CancellationTokenSource)</a></td><td>
Creates a CompatibleCancellationToken based on an existing system cancellation token source.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_CompatibleCancellationToken__ctor">CompatibleCancellationToken(CancellationToken)</a></td><td>
Creates a CompatibleCancellationToken based on an existing GSF cancellation token.</td></tr></table>&nbsp;
<a href="#compatiblecancellationtoken-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_CompatibleCancellationToken_IsCancelled">IsCancelled</a></td><td>
Gets a value that indicates whether the operation has been cancelled.</td></tr></table>&nbsp;
<a href="#compatiblecancellationtoken-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_CompatibleCancellationToken_Cancel">Cancel</a></td><td>
Cancels the operation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Threading_CompatibleCancellationToken_Finalize">Finalize</a></td><td>
Handle disposing of locally allocated resources, if any.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_CompatibleCancellationToken_GetToken">GetToken</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> associated with this CompatibleCancellationToken.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_CompatibleCancellationToken_GetTokenSource">GetTokenSource</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a> associated with this CompatibleCancellationToken.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#compatiblecancellationtoken-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_CompatibleCancellationToken_op_Implicit_2">Implicit(CancellationToken to CompatibleCancellationToken)</a></td><td>
Implicitly converts existing system cancellation token to a CompatibleCancellationToken.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_CompatibleCancellationToken_op_Implicit_3">Implicit(CancellationTokenSource to CompatibleCancellationToken)</a></td><td>
Implicitly converts existing system cancellation token source to a CompatibleCancellationToken.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_CompatibleCancellationToken_op_Implicit">Implicit(CompatibleCancellationToken to CancellationToken)</a></td><td>
Implicitly converts a CompatibleCancellationToken to an associated <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a>.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_CompatibleCancellationToken_op_Implicit_1">Implicit(CompatibleCancellationToken to CancellationTokenSource)</a></td><td>
Implicitly converts a CompatibleCancellationToken to an associated <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a>.</td></tr></table>&nbsp;
<a href="#compatiblecancellationtoken-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#compatiblecancellationtoken-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />
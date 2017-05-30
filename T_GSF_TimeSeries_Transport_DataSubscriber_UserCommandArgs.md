# DataSubscriber.UserCommandArgs Class
 

EventArgs implementation for handling user commands.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">System.EventArgs</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.TimeSeries.Transport.DataSubscriber.UserCommandArgs<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class UserCommandArgs : <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>
```

**VB**<br />
``` VB
Public Class UserCommandArgs
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>
```

**C++**<br />
``` C++
public ref class UserCommandArgs : public <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>
```

**F#**<br />
``` F#
type UserCommandArgs =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.UserCommandArgs = function();

Type.createClass(
	'GSF.TimeSeries.Transport.UserCommandArgs',
	<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>);
```

The DataSubscriber.UserCommandArgs type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs__ctor">DataSubscriber.UserCommandArgs</a></td><td>
Creates a new instance of the DataSubscriber.UserCommandArgs class.</td></tr></table>&nbsp;
<a href="#datasubscriber.usercommandargs-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs_Buffer">Buffer</a></td><td>
Gets the buffer containing the message from the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs_Command">Command</a></td><td>
Gets the code for the user command.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs_Length">Length</a></td><td>
Gets the length of the message in the buffer, including the header.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs_Response">Response</a></td><td>
Gets the code for the server's response.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs_StartIndex">StartIndex</a></td><td>
Gets the index into the buffer used to skip the header.</td></tr></table>&nbsp;
<a href="#datasubscriber.usercommandargs-class">Back to Top</a>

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
<a href="#datasubscriber.usercommandargs-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#datasubscriber.usercommandargs-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />
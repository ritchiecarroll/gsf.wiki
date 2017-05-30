# CommonFrameHeader Class
 

Represents the common header for a F-NET frame of data.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Parsing_CommonHeaderBase_1">GSF.Parsing.CommonHeaderBase</a>(<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.FNET.CommonFrameHeader<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class CommonFrameHeader : <a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>
```

**VB**<br />
``` VB
Public Class CommonFrameHeader
	Inherits <a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>)
```

**C++**<br />
``` C++
public ref class CommonFrameHeader : public <a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>
```

**F#**<br />
``` F#
type CommonFrameHeader =  
    class
        inherit <a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase</a><<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.FNET.CommonFrameHeader = function();

Type.createClass(
	'GSF.PhasorProtocols.FNET.CommonFrameHeader',
	<a href="T_GSF_Parsing_CommonHeaderBase_1">GSF.Parsing.CommonHeaderBase`1</a>);
```

The CommonFrameHeader type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_FNET_CommonFrameHeader__ctor">CommonFrameHeader</a></td><td>
Creates a new CommonFrameHeader from given *buffer*.</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_FNET_CommonFrameHeader_DataElements">DataElements</a></td><td>
Gets F-NET data elements parsed during construction.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_FNET_CommonFrameHeader_ParsedLength">ParsedLength</a></td><td>
Gets length of data parsed during construction.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_CommonHeaderBase_1_State">State</a></td><td>
Gets or sets any additional state information that might be needed for parsing.
 (Inherited from <a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase(TTypeIdentifier)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_CommonHeaderBase_1_TypeID">TypeID</a></td><td>
Gets or sets the identifier used for identifying the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> to be parsed.
 (Inherited from <a href="T_GSF_Parsing_CommonHeaderBase_1">CommonHeaderBase(TTypeIdentifier)</a>.)</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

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
<a href="#commonframeheader-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#commonframeheader-class">Back to Top</a>

## Remarks
Because of its simplicity, all F-NET parsing is handled in the constructor of this class. Subsequently all parsed data is available as an array of strings where needed.

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET Namespace</a><br />
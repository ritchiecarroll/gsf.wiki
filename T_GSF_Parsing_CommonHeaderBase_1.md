# CommonHeaderBase(*TTypeIdentifier*) Class
 

Represents the base class for a common binary image header implementation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Parsing.CommonHeaderBase(TTypeIdentifier)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Packets_PacketCommonHeader">GSF.Historian.Packets.PacketCommonHeader</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_FNET_CommonFrameHeader">GSF.PhasorProtocols.FNET.CommonFrameHeader</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_Macrodyne_CommonFrameHeader">GSF.PhasorProtocols.Macrodyne.CommonFrameHeader</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader">GSF.PhasorProtocols.SelFastMessage.CommonFrameHeader</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class CommonHeaderBase<TTypeIdentifier> : <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><TTypeIdentifier>

```

**VB**<br />
``` VB
Public MustInherit Class CommonHeaderBase(Of TTypeIdentifier)
	Implements <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a>(Of TTypeIdentifier)
```

**C++**<br />
``` C++
generic<typename TTypeIdentifier>
public ref class CommonHeaderBase abstract : <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><TTypeIdentifier>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type CommonHeaderBase<'TTypeIdentifier> =  
    class
        interface <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><'TTypeIdentifier>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TTypeIdentifier</dt><dd>Type of identifier used to distinguish output types.</dd></dl>&nbsp;
The CommonHeaderBase(TTypeIdentifier) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Parsing_CommonHeaderBase_1__ctor">CommonHeaderBase(TTypeIdentifier)</a></td><td>
Initializes a new instance of the CommonHeaderBase(TTypeIdentifier) class</td></tr></table>&nbsp;
<a href="#commonheaderbase(*ttypeidentifier*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_CommonHeaderBase_1_State">State</a></td><td>
Gets or sets any additional state information that might be needed for parsing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_CommonHeaderBase_1_TypeID">TypeID</a></td><td>
Gets or sets the identifier used for identifying the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> to be parsed.</td></tr></table>&nbsp;
<a href="#commonheaderbase(*ttypeidentifier*)-class">Back to Top</a>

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
<a href="#commonheaderbase(*ttypeidentifier*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#commonheaderbase(*ttypeidentifier*)-class">Back to Top</a>

## Remarks
Here is an example of a possible derived class constructor that has an integer TypeID as the first 4 bytes in the image: 
```
public CommonHeader(object state, byte[] binaryImage, int startIndex, int length)
{
    if (length > 3)
    {
        TypeID = LittleEndian.ToInt32(binaryImage, startIndex);
        State = state;
    }
    else
        throw new InvalidOperationException("Malformed image");
}
```


## See Also


#### Reference
<a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />
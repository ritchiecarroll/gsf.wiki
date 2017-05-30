# ConnectionParameters Class
 

Represents the extra connection parameters available for a connection to an IEC 61850-90-5 stream.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ConnectionParametersBase">GSF.PhasorProtocols.ConnectionParametersBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.IEC61850_90_5.ConnectionParameters<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class ConnectionParameters : <a href="T_GSF_PhasorProtocols_ConnectionParametersBase">ConnectionParametersBase</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class ConnectionParameters
	Inherits <a href="T_GSF_PhasorProtocols_ConnectionParametersBase">ConnectionParametersBase</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class ConnectionParameters : public <a href="T_GSF_PhasorProtocols_ConnectionParametersBase">ConnectionParametersBase</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type ConnectionParameters =  
    class
        inherit <a href="T_GSF_PhasorProtocols_ConnectionParametersBase">ConnectionParametersBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.ConnectionParameters = function();

Type.createClass(
	'GSF.PhasorProtocols.IEC61850_90_5.ConnectionParameters',
	<a href="T_GSF_PhasorProtocols_ConnectionParametersBase">GSF.PhasorProtocols.ConnectionParametersBase</a>);
```

The ConnectionParameters type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters__ctor">ConnectionParameters()</a></td><td>
Creates a new ConnectionParameters.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters__ctor_1">ConnectionParameters(SerializationInfo, StreamingContext)</a></td><td>
Creates a new ConnectionParameters from serialization parameters.</td></tr></table>&nbsp;
<a href="#connectionparameters-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_GuessConfiguration">GuessConfiguration</a></td><td>
Gets or sets flag that determines if system should try to guess at a possible configuration given payload size.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_IgnoreSampleSizeValidationFailures">IgnoreSampleSizeValidationFailures</a></td><td>
Gets or sets flag that determines if system should ignore sample size validation errors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_IgnoreSignatureValidationFailures">IgnoreSignatureValidationFailures</a></td><td>
Gets or sets flag that determines if system should ignore checksum signature validation errors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_ParseRedundantASDUs">ParseRedundantASDUs</a></td><td>
Gets or sets flag that determines if system should expose redundantly parsed ASDUs.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_PhasorAngleFormat">PhasorAngleFormat</a></td><td>
Gets or sets flag that determines the phasor angle parsing format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_UseETRConfiguration">UseETRConfiguration</a></td><td>
Gets or sets flag that determines if system should find associated ETR file using MSVID with same name for configuration.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ConnectionParametersBase_ValuesAreValid">ValuesAreValid</a></td><td>
Determines if custom connection parameters are valid.
 (Inherited from <a href="T_GSF_PhasorProtocols_ConnectionParametersBase">ConnectionParametersBase</a>.)</td></tr></table>&nbsp;
<a href="#connectionparameters-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Overrides <a href="M_GSF_PhasorProtocols_ConnectionParametersBase_GetObjectData">ConnectionParametersBase.GetObjectData(SerializationInfo, StreamingContext)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#connectionparameters-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_DefaultGuessConfiguration">DefaultGuessConfiguration</a></td><td>
Default value for <a href="P_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_GuessConfiguration">GuessConfiguration</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_DefaultIgnoreSampleSizeValidationFailures">DefaultIgnoreSampleSizeValidationFailures</a></td><td>
Default value for <a href="P_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_IgnoreSampleSizeValidationFailures">IgnoreSampleSizeValidationFailures</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_DefaultIgnoreSignatureValidationFailures">DefaultIgnoreSignatureValidationFailures</a></td><td>
Default value for <a href="P_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_IgnoreSignatureValidationFailures">IgnoreSignatureValidationFailures</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_DefaultParseRedundantASDUs">DefaultParseRedundantASDUs</a></td><td>
Default value for <a href="P_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_ParseRedundantASDUs">ParseRedundantASDUs</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_DefaultPhasorAngleFormat">DefaultPhasorAngleFormat</a></td><td>
Default value for <a href="P_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_PhasorAngleFormat">PhasorAngleFormat</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_DefaultUseETRConfiguration">DefaultUseETRConfiguration</a></td><td>
Default value for <a href="P_GSF_PhasorProtocols_IEC61850_90_5_ConnectionParameters_UseETRConfiguration">UseETRConfiguration</a> property.</td></tr></table>&nbsp;
<a href="#connectionparameters-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#connectionparameters-class">Back to Top</a>

## Remarks
This class is designed to be exposed by a "PropertyGrid" so a UI can request protocol specific connection parameters. As a result the <a href="http://msdn2.microsoft.com/en-us/library/w0ee2hf1" target="_blank">CategoryAttribute</a> and <a href="http://msdn2.microsoft.com/en-us/library/xwb66ftt" target="_blank">DescriptionAttribute</a> elements should be defined for each of the exposed properties.

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />
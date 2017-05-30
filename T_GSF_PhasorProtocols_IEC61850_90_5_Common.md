# Common Class
 

Common IEC 61850-90-5 declarations and functions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PhasorProtocols.IEC61850_90_5.Common<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Common
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class Common
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class Common abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type Common =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.Common = function();

Type.createClass(
	'GSF.PhasorProtocols.IEC61850_90_5.Common');
```

The Common type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_EncodeTagLength_1">EncodeTagLength(UInt16, Byte[], Int32)</a></td><td>
Encodes sample value tag length (currently limited to 16-bits).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_EncodeTagLength">EncodeTagLength(UInt16, SampledValueTag, Byte[], Int32)</a></td><td>
Encodes sampled value tag with only a 16-bit length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_EncodeTagValue">EncodeTagValue(Byte, SampledValueTag, Byte[], Int32)</a></td><td>
Encodes byte based sampled value tag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_EncodeTagValue_1">EncodeTagValue(String, SampledValueTag, Byte[], Int32)</a></td><td>
Encodes string based sampled value tag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_EncodeTagValue__1">EncodeTagValue(T)(T, SampledValueTag, Byte[], Int32)</a></td><td>
Encodes primitive type sampled value tag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_ParseByteTag">ParseByteTag</a></td><td>
Validates and parses byte length sample value tag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_ParseStringTag">ParseStringTag</a></td><td>
Validates and parses string sample value tag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_ParseTagLength">ParseTagLength</a></td><td>
Gets decoded sample value tag length (currently limited to 16-bits).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_ParseUInt16Tag">ParseUInt16Tag</a></td><td>
Validates and parses 2-byte length sample value tag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_ParseUInt24Tag">ParseUInt24Tag</a></td><td>
Validates and parses 3-byte length sample value tag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_ParseUInt32Tag">ParseUInt32Tag</a></td><td>
Validates and parses 4-byte length sample value tag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_ParseUInt64Tag">ParseUInt64Tag</a></td><td>
Validates and parses 8-byte length sample value tag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PhasorProtocols_IEC61850_90_5_Common_ValidateTag">ValidateTag</a></td><td>
Validates sample value tag exists and skips past it.</td></tr></table>&nbsp;
<a href="#common-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_Common_CltpTag">CltpTag</a></td><td>
Marker for a connectionless transport protocol tag in IEC 61850-90-5 data frames.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_Common_DummyKey">DummyKey</a></td><td>
Temporary key used by IEC 61850-90-5 draft implementations.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_Common_KeySize">KeySize</a></td><td>
Size of keys.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_Common_MaximumAnalogValues">MaximumAnalogValues</a></td><td>
Absolute maximum number of possible analog values that could fit into a data frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_Common_MaximumDataLength">MaximumDataLength</a></td><td>
Absolute maximum data length (in bytes) that could fit into any frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_Common_MaximumDigitalValues">MaximumDigitalValues</a></td><td>
Absolute maximum number of possible digital values that could fit into a data frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_Common_MaximumExtendedDataLength">MaximumExtendedDataLength</a></td><td>
Absolute maximum number of bytes of extended data that could fit into a command frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_Common_MaximumPhasorValues">MaximumPhasorValues</a></td><td>
Absolute maximum number of possible phasor values that could fit into a data frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_Common_SessionHeaderSize">SessionHeaderSize</a></td><td>
Common session header size.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_Common_Timebase">Timebase</a></td><td>
Timebase used by IEC 61850-90-5 protocol implementation.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_IEC61850_90_5_Common_TimeQualityFlagsMask">TimeQualityFlagsMask</a></td><td>
Time quality flags mask.</td></tr></table>&nbsp;
<a href="#common-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />
# Common Methods
 

The <a href="T_GSF_PhasorProtocols_IEC61850_90_5_Common">Common</a> type exposes the following members.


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
<a href="#common-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_Common">Common Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />
# Common Fields
 

The <a href="T_GSF_PhasorProtocols_Macrodyne_Common">Common</a> type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_GpsStatusMask">GpsStatusMask</a></td><td>
Macrodyne GPS status mask (from Status 2 byte, bits 3-4).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_GpsSynchronizationBit">GpsSynchronizationBit</a></td><td>
GPS synchronization bit (from Status 2 byte, bits 7): set = last time mark was true / tracking, not set = last time mark was false / not tracking.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_MaximumAnalogValues">MaximumAnalogValues</a></td><td>
Absolute maximum number of possible analog values that could fit into a data frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_MaximumDataLength">MaximumDataLength</a></td><td>
Absolute maximum data length (in bytes) that could fit into any frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_MaximumDigitalValues">MaximumDigitalValues</a></td><td>
Absolute maximum number of possible digital values that could fit into a data frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_MaximumExtendedDataLength">MaximumExtendedDataLength</a></td><td>
Absolute maximum number of bytes of extended data that could fit into a command frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_MaximumPhasorValues">MaximumPhasorValues</a></td><td>
Absolute maximum number of possible phasor values that could fit into a data frame.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_ReferenceInputPortBit">ReferenceInputPortBit</a></td><td>
Reference input port bit (from Status 2 byte, bits 5): set = port 3, not set = port 4.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_ReferenceOutputPortBit">ReferenceOutputPortBit</a></td><td>
Reference output port bit (from Status 2 byte, bits 6): set = port 2, not set = port 1.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PhasorProtocols_Macrodyne_Common_TriggerReasonMask">TriggerReasonMask</a></td><td>
Macrodyne trigger reason mask (from Status 2 byte, bits 0-2).</td></tr></table>&nbsp;
<a href="#common-fields">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_Common">Common Class</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />
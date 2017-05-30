# LogMessage Fields
 

The <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a> type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_CurrentStackMessages">CurrentStackMessages</a></td><td>
The message stack that existed when this <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a> was published.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_CurrentStackTrace">CurrentStackTrace</a></td><td>
The stack trace that existed when this <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a> was published.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_Details">Details</a></td><td>
A long text field with the details of the message. Can be String.Empty.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_EventPublisherDetails">EventPublisherDetails</a></td><td>
Contains details about the <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> that published this <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_Exception">Exception</a></td><td>
An exception object if one is provided. Can be null. Since the exception is not serialized to the disk, it will be null when loaded.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_ExceptionString">ExceptionString</a></td><td>
A string representation of the exception. Can be String.Empty. If loaded from the disk, since exception objects cannot be serialized, the <a href="F_GSF_Diagnostics_LogMessage_Exception">Exception</a> will be null and this field will have the string representation of <a href="F_GSF_Diagnostics_LogMessage_Exception">Exception</a></td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_InitialStackMessages">InitialStackMessages</a></td><td>
The message stack that existed when the <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a> was originally constructed.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_InitialStackTrace">InitialStackTrace</a></td><td>
The stack trace that existed when the <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a> was originally constructed.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_ManagedThreadID">ManagedThreadID</a></td><td>
The Managed Thread ID of the thread that created this message. This is primarily to assist in future log viewing applications where it is beneficial to track the thread.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_Message">Message</a></td><td>
A specific message about the event giving more specifics about the actual message. Typically, this will be up to 1 line of text. Can be String.Empty.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_PreviousFirstChanceExceptionSequenceNumber">PreviousFirstChanceExceptionSequenceNumber</a></td><td>
A sequence number maintained by each thread thread of the previous first chance exception that was thrown. This is used to assist LogFileViewer associate log messages with properly handled first chance exceptions.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_UtcTime">UtcTime</a></td><td>
The time that the message was created.</td></tr></table>&nbsp;
<a href="#logmessage-fields">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogMessage">LogMessage Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />
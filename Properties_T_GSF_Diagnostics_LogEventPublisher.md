# LogEventPublisher Properties
 

The <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_LogEventPublisher_HasSubscribers">HasSubscribers</a></td><td>
Gets if this publisher has any subscribers to it. This does not have to be checked as messages won't route if there are not subscribers. This is mainly used to skip the code that would generate the data for the <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_LogEventPublisher_ShouldRaiseMessageSupressionNotifications">ShouldRaiseMessageSupressionNotifications</a></td><td>
Gets/Sets if a log message should be generated when message suppression occurs. Default is true;</td></tr></table>&nbsp;
<a href="#logeventpublisher-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />
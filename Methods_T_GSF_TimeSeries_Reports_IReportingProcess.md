# IReportingProcess Methods
 

The <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_IReportingProcess_CleanReportLocation">CleanReportLocation</a></td><td>
Deletes reports from the <a href="P_GSF_TimeSeries_Reports_IReportingProcess_ReportLocation">ReportLocation</a> that have been idle for the length of the <a href="P_GSF_TimeSeries_Reports_IReportingProcess_IdleReportLifetime">IdleReportLifetime</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_IReportingProcess_GenerateReport">GenerateReport</a></td><td>
Queues up a report to be generated on a separate thread.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_IReportingProcess_GetArguments">GetArguments()</a></td><td>
Gets the command line arguments for the reporting process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_IReportingProcess_GetArguments_1">GetArguments(DateTime, Boolean)</a></td><td>
Gets the command line arguments for the reporting process for a given report date.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_IReportingProcess_GetPendingReportsList">GetPendingReportsList</a></td><td>
Returns the list of reports which are in the queue but are yet to be generated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_IReportingProcess_GetReportsList">GetReportsList</a></td><td>
Returns the list of reports that are available from the report location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_IPersistSettings_LoadSettings">LoadSettings</a></td><td>
Loads saved settings from the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_IPersistSettings_SaveSettings">SaveSettings</a></td><td>
Saves settings to the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_IReportingProcess_SetArguments">SetArguments</a></td><td>
Applies any received command line arguments for the reporting process.</td></tr></table>&nbsp;
<a href="#ireportingprocess-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess Interface</a><br /><a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />
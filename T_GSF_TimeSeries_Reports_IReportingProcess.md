# IReportingProcess Interface
 

Defines an interface for reporting processes.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IReportingProcess : <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
Public Interface IReportingProcess
	Inherits <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
public interface class IReportingProcess : <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
type IReportingProcess =  
    interface
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Reports.IReportingProcess = function();
GSF.TimeSeries.Reports.IReportingProcess.createInterface('GSF.TimeSeries.Reports.IReportingProcess');
```

The IReportingProcess type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_IReportingProcess_ArchiveFilePath">ArchiveFilePath</a></td><td>
Gets or sets the path to the archive file to which the statistics required for reporting are archived.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_IReportingProcess_Company">Company</a></td><td>
Gets or sets the name of the company to be displayed on reports.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_IReportingProcess_EnableReportEmail">EnableReportEmail</a></td><td>
Gets or sets flag to enable e-mailing of reports.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_IReportingProcess_FromAddress">FromAddress</a></td><td>
Gets or sets the "from" address to use when e-mailing reports.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_IReportingProcess_IdleReportLifetime">IdleReportLifetime</a></td><td>
Gets or sets the minimum lifetime of a report since the last time it was accessed, in days.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Name">Name</a></td><td>
Gets the name of the object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_PersistSettings">PersistSettings</a></td><td>
Determines whether the object settings are to be persisted to the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_IReportingProcess_ReportLocation">ReportLocation</a></td><td>
Gets or sets the directory to which reports will be written.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_IReportingProcess_ReportType">ReportType</a></td><td>
Gets report type (i.e., name) for this reporting process.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category name under which the object settings are persisted in the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_IReportingProcess_SmtpServer">SmtpServer</a></td><td>
Gets or sets SMTP server to use when e-mailing reports.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Status">Status</a></td><td>
Gets the current status details about object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_IReportingProcess_Title">Title</a></td><td>
Gets or sets the title to be displayed on reports.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_IReportingProcess_ToAddresses">ToAddresses</a></td><td>
Gets or sets the comma separated "to" addresses to use when e-mailing reports.</td></tr></table>&nbsp;
<a href="#ireportingprocess-interface">Back to Top</a>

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
<a href="#ireportingprocess-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />
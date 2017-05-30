# ReportingProcessBase Class
 

Represents the base functionality for reporting processes.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.Reports.ReportingProcessBase<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Reports_CompletenessReportingProcess">GSF.TimeSeries.Reports.CompletenessReportingProcess</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Reports_CorrectnessReportingProcess">GSF.TimeSeries.Reports.CorrectnessReportingProcess</a><br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class ReportingProcessBase : <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
Public MustInherit Class ReportingProcessBase
	Implements <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
public ref class ReportingProcessBase abstract : <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ReportingProcessBase =  
    class
        interface <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Reports.ReportingProcessBase = function();

Type.createClass(
	'GSF.TimeSeries.Reports.ReportingProcessBase',
	null,
	<a href="T_GSF_TimeSeries_Reports_IReportingProcess">GSF.TimeSeries.Reports.IReportingProcess</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>,
	<a href="T_GSF_Configuration_IPersistSettings">GSF.Configuration.IPersistSettings</a>);
```

The ReportingProcessBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Reports_ReportingProcessBase__ctor">ReportingProcessBase</a></td><td>
Creates a new instance of the ReportingProcessBase class.</td></tr></table>&nbsp;
<a href="#reportingprocessbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_ArchiveFilePath">ArchiveFilePath</a></td><td>
Gets or sets the path to the archive file to which the statistics required for reporting are archived.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_Company">Company</a></td><td>
Gets or sets the name of the company to be displayed on reports.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_EnableReportEmail">EnableReportEmail</a></td><td>
Gets or sets flag to enable e-mailing of reports.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_FromAddress">FromAddress</a></td><td>
Gets or sets the "from" address to use when e-mailing reports.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_IdleReportLifetime">IdleReportLifetime</a></td><td>
Gets or sets the minimum lifetime of a report since the last time it was accessed, in days.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_PersistSettings">PersistSettings</a></td><td>
Determines whether the object settings are to be persisted to the config file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_ReportLocation">ReportLocation</a></td><td>
Gets or sets the directory to which reports will be written.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_ReportType">ReportType</a></td><td>
Gets report type, i.e., basically the report name associated with this reporting process.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category name under which the object settings are persisted in the config file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_SmtpPassword">SmtpPassword</a></td><td>
Gets or sets the password used to authenticate to the SMTP server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_SmtpSecurePassword">SmtpSecurePassword</a></td><td>
Gets or sets the password used to authenticate to the SMTP server as a secure string.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_SmtpServer">SmtpServer</a></td><td>
Gets or sets SMTP server to use when e-mailing reports.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_SmtpUsername">SmtpUsername</a></td><td>
Gets or sets the username used to authenticate to the SMTP server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_Status">Status</a></td><td>
Gets the current status details about reporting process.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_Title">Title</a></td><td>
Gets or sets the title to be displayed on reports.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_ToAddresses">ToAddresses</a></td><td>
Gets or sets the comma separated "to" addresses to use when e-mailing reports.</td></tr></table>&nbsp;
<a href="#reportingprocessbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_ReportingProcessBase_CleanReportLocation">CleanReportLocation</a></td><td>
Deletes reports from the <a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_ReportLocation">ReportLocation</a> that have been idle for the length of the <a href="P_GSF_TimeSeries_Reports_ReportingProcessBase_IdleReportLifetime">IdleReportLifetime</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_ReportingProcessBase_GenerateReport">GenerateReport</a></td><td>
Queues up a report to be generated on a separate thread.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_ReportingProcessBase_GetArguments">GetArguments()</a></td><td>
Gets the command line arguments for the reporting process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_ReportingProcessBase_GetArguments_1">GetArguments(DateTime, Boolean)</a></td><td>
Gets the command line arguments for the reporting process for a given report date.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_ReportingProcessBase_GetPendingReportsList">GetPendingReportsList</a></td><td>
Returns the list of reports which are in the queue but are yet to be generated.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_ReportingProcessBase_GetReportsList">GetReportsList</a></td><td>
Returns the list of reports that are available from the report location.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_ReportingProcessBase_LoadSettings">LoadSettings</a></td><td>
Loads saved settings from the config file.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_ReportingProcessBase_SaveSettings">SaveSettings</a></td><td>
Saves settings to the config file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Reports_ReportingProcessBase_SetArguments">SetArguments</a></td><td>
Applies any received command line arguments for the reporting process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#reportingprocessbase-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#reportingprocessbase-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />
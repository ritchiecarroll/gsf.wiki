# GSF.Diagnostics Namespace
 

Contains classes used to simplify and standardize performance monitoring for applications.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_DisposableLoggingClassBase">DisposableLoggingClassBase</a></td><td>
A helper class that implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> that will raise log messages when this class is not properly disposed of.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a></td><td>
Can be used to publish event messages.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogEventPublisherDetails">LogEventPublisherDetails</a></td><td>
Information about the <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> that published this message.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogFileCompactor">LogFileCompactor</a></td><td>
A method to read all of the logs in a single file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogFileReader">LogFileReader</a></td><td>
A method to read all of the logs in a single file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogFileWriter">LogFileWriter</a></td><td>
A log subscriber that will log messages to a file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_Logger">Logger</a></td><td>
Manages the collection and reporting of logging information in a system.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogMessage">LogMessage</a></td><td>
An individual log message.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a></td><td>
A publisher of log messages.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogStackFrame">LogStackFrame</a></td><td>
Provides information about the specific stack frame.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a></td><td>
Represents an immutable list of stack messages.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogStackTrace">LogStackTrace</a></td><td>
Provides stack trace data that can be serialized to a stream.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogSubscriber">LogSubscriber</a></td><td>
Subscribes to log events.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogSubscriptionConsole">LogSubscriptionConsole</a></td><td>
Creates a <a href="T_GSF_Diagnostics_LogSubscriber">LogSubscriber</a> that will write messages to the <a href="N_GSF_Console">GSF.Console</a></td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_LogSubscriptionFileWriter">LogSubscriptionFileWriter</a></td><td>
A log subscription that will write messages to a file</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a></td><td>
Represents an extension of the basic <a href="http://msdn2.microsoft.com/en-us/library/3t90y2y1" target="_blank">PerformanceCounter</a> providing additional statistical logic.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Diagnostics_PerformanceMonitor">PerformanceMonitor</a></td><td>
Represents a process performance monitor that operates similar to the Windows Performance Monitor utility that can be used to monitor system performance.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_PublisherTypeDefinition">PublisherTypeDefinition</a></td><td>
Contains all of the metadata associated with a <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> that will be serialized to the disk.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_ThreadPoolMonitor">ThreadPoolMonitor</a></td><td>
This class will monitor the performance of the ThreadPool and report any indications of system stress.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_ThreadPoolTrace">ThreadPoolTrace</a></td><td>
Executes a trace on the <a href="http://msdn2.microsoft.com/en-us/library/y5htx827" target="_blank">ThreadPool</a> for all callbacks currently queued. This will not include work items that have a time delayed callback.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Diagnostics_TimerTrace">TimerTrace</a></td><td>
Executes a trace on the <a href="http://msdn2.microsoft.com/en-us/library/saba8ksx" target="_blank">Timer</a> for all queued timers.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_GSF_Diagnostics_MessageRate">MessageRate</a></td><td>
Defines a message rate for the message suppression algorithm</td></tr></table>

## Delegates
&nbsp;<table><tr><th></th><th>Delegate</th><th>Description</th></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_GSF_Diagnostics_NewLogMessageEventHandler">NewLogMessageEventHandler</a></td><td>
A log message delegate</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Diagnostics_MessageClass">MessageClass</a></td><td>
Gets the classification of the message.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a></td><td>
Various flags that can be attributed to a <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a></td><td>
The level of importance of a message that is being raised. Increasing from Debug, Info, Warning, Error, Critical. None can be specified, but this indicates an importance level cannot be properly identified, and the message will be routed based on <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Diagnostics_MessageLevelFlags">MessageLevelFlags</a></td><td>
The level of importance of a message that is being raised. Increasing from Debug, Info, Warning, Error, Critical. None can be specified, but this indicates an importance level cannot be properly identified, and the message will be routed based on <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Diagnostics_MessageSuppression">MessageSuppression</a></td><td>
Indicates the suppression level that this message received</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a></td><td>
General Verbose Levels exposed to the user for application logging.</td></tr></table>&nbsp;

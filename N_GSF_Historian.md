# GSF.Historian Namespace
 

Contains fundamental classes used by all historian code.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_DataListener">DataListener</a></td><td>
Represents a listener that can receive time-series data in real-time using <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a>s.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_QualityExtensions">QualityExtensions</a></td><td>
Defines extension methods for (and related to) <a href="T_GSF_Historian_Quality">Quality</a> enumeration.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_TimeTag">TimeTag</a></td><td>
Represents a historian time tag as number of seconds from the <a href="F_GSF_Historian_TimeTag_BaseDate">BaseDate</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Historian_TimeTagException">TimeTagException</a></td><td>
Represents an exception related to <a href="T_GSF_Historian_TimeTag">TimeTag</a> instances.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Historian_IArchive">IArchive</a></td><td>
Defines a repository where time-series data is warehoused by a historian.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Historian_IDataPoint">IDataPoint</a></td><td>
Defines time-series data warehoused by a historian.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Historian_Quality">Quality</a></td><td>
Indicates the quality of time-series data.</td></tr></table>&nbsp;

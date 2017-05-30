# GSF.TimeSeries Namespace
 

Contains classes used to abstractly define time-series measured values and provide mechanisms for managing measurements.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_Alarm">Alarm</a></td><td>
Represents an alarm that tests the values of an incoming signal to determine the state of alarm.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_BufferBlockMeasurement">BufferBlockMeasurement</a></td><td>
Represents a byte buffer that can be transported through the system as a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a></td><td>
Measurement concentrator base class.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_ConsoleHost">ConsoleHost</a></td><td>
Console application operations used to host the time-series framework service.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_DebugHostBase">DebugHostBase</a></td><td>
Windows form application used to host the time-series framework service.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_Frame">Frame</a></td><td>
Implementation of a basic <a href="T_GSF_TimeSeries_IFrame">IFrame</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_IMeasurementExtensions">IMeasurementExtensions</a></td><td>
Defines static extension functions for <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> implementations.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_ImmediateMeasurements">ImmediateMeasurements</a></td><td>
Represents the absolute latest measurement values received by a <a href="T_GSF_TimeSeries_ConcentratorBase">ConcentratorBase</a> implementation.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_InstallerBase">InstallerBase</a></td><td>
Defines a common installer class for the applications based on the time-series framework.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_Measurement">Measurement</a></td><td>
Represents a basic measurement implementation.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a></td><td>
Represents a primary key for a measurement.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_MeasurementMetadata">MeasurementMetadata</a></td><td>
Represents a set of meta-data fields for <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that should rarely change.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_PrecisionInputTimer">PrecisionInputTimer</a></td><td>
Precision input timer.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_ServiceClientBase">ServiceClientBase</a></td><td>
Represents a client that can remotely access the time-series framework service host.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_ServiceHostBase">ServiceHostBase</a></td><td>
Represents the time-series framework service host.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_TemporalMeasurement">TemporalMeasurement</a></td><td>
Represents a time constrained measured value.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_TimeSeries_TimeSeriesStartupOperations">TimeSeriesStartupOperations</a></td><td>
Defines a data operations to be performed at startup.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_TimeSeries_IDevice">IDevice</a></td><td>
Represents a device that acts as a source of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>s.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_TimeSeries_IFrame">IFrame</a></td><td>
Abstract frame interface representing a collection of measurements at an exact moment in time.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a></td><td>
Represents an interface for an abstract measurement value measured by a device at an exact time.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a></td><td>
Represents the fundamental binary value interface for a time-series value.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_TimeSeries_ITimeSeriesValue_1">ITimeSeriesValue(T)</a></td><td>
Represents the fundamental typed interface for a time-series value.</td></tr></table>

## Delegates
&nbsp;<table><tr><th></th><th>Delegate</th><th>Description</th></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_GSF_TimeSeries_MeasurementValueFilterFunction">MeasurementValueFilterFunction</a></td><td>
Method signature for function used to apply a value filter over a sequence of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> values.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_TimeSeries_AlarmOperation">AlarmOperation</a></td><td>
Represents the operation to be performed when testing values from an incoming signal.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_TimeSeries_AlarmSeverity">AlarmSeverity</a></td><td>
Represents the severity of alarms.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_TimeSeries_AlarmState">AlarmState</a></td><td>
Represents the two states that an alarm can be in: raised or cleared.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_TimeSeries_ConfigurationType">ConfigurationType</a></td><td>
Configuration data source type enumeration.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_TimeSeries_DownsamplingMethod">DownsamplingMethod</a></td><td>
Down-sampling method enumeration.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_TimeSeries_MeasurementStateFlags">MeasurementStateFlags</a></td><td>
Measurement state flags.</td></tr></table>&nbsp;

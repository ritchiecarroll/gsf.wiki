# SerializableTimeSeriesData Class
 

Represents a container for <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a>s that can be serialized using <a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">XmlSerializer</a> or <a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">DataContractJsonSerializer</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.DataServices.SerializableTimeSeriesData<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/0th2hysa" target="_blank">XmlTypeAttribute</a>("TimeSeriesData")]
[<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>(Name = "TimeSeriesData", Namespace = "")]
public class SerializableTimeSeriesData
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/0th2hysa" target="_blank">XmlTypeAttribute</a>("TimeSeriesData")>
<<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>(Name := "TimeSeriesData", Namespace := "")>
Public Class SerializableTimeSeriesData
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/0th2hysa" target="_blank">XmlTypeAttribute</a>(L"TimeSeriesData")]
[<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>(Name = L"TimeSeriesData", Namespace = L"")]
public ref class SerializableTimeSeriesData
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/0th2hysa" target="_blank">XmlTypeAttribute</a>("TimeSeriesData")>]
[<<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>(Name = "TimeSeriesData", Namespace = "")>]
type SerializableTimeSeriesData =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.DataServices.SerializableTimeSeriesData = function();

Type.createClass(
	'GSF.Historian.DataServices.SerializableTimeSeriesData');
```

The SerializableTimeSeriesData type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_SerializableTimeSeriesData__ctor">SerializableTimeSeriesData()</a></td><td>
Initializes a new instance of the SerializableTimeSeriesData class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_SerializableTimeSeriesData__ctor_1">SerializableTimeSeriesData(IEnumerable(IDataPoint))</a></td><td>
Initializes a new instance of the SerializableTimeSeriesData class.</td></tr></table>&nbsp;
<a href="#serializabletimeseriesdata-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataServices_SerializableTimeSeriesData_TimeSeriesDataPoints">TimeSeriesDataPoints</a></td><td>
Gets or sets the <a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">SerializableTimeSeriesDataPoint</a>s contained in the SerializableTimeSeriesData.</td></tr></table>&nbsp;
<a href="#serializabletimeseriesdata-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#serializabletimeseriesdata-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#serializabletimeseriesdata-class">Back to Top</a>

## Examples
This is the output for SerializableTimeSeriesData serialized using <a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">XmlSerializer</a>: 
```
<?xml version="1.0" encoding="utf-8" ?> 
<TimeSeriesData xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <TimeSeriesDataPoints>
    <TimeSeriesDataPoint HistorianID="1" Time="21-Aug-2009 14:29:52.634" Value="59.9537773" Quality="Good" /> 
    <TimeSeriesDataPoint HistorianID="2" Time="21-Aug-2009 14:29:52.668" Value="60.0351028" Quality="Good" /> 
    <TimeSeriesDataPoint HistorianID="3" Time="21-Aug-2009 14:29:52.702" Value="59.99268" Quality="Good" /> 
    <TimeSeriesDataPoint HistorianID="4" Time="21-Aug-2009 14:29:52.736" Value="59.99003" Quality="Good" /> 
    <TimeSeriesDataPoint HistorianID="5" Time="21-Aug-2009 14:29:52.770" Value="59.9532661" Quality="Good" /> 
  </TimeSeriesDataPoints>
</TimeSeriesData>
```
 This is the output for SerializableTimeSeriesData serialized using <a href="http://msdn2.microsoft.com/en-us/library/ms405768" target="_blank">DataContractSerializer</a>: 
```
<TimeSeriesData xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
  <TimeSeriesDataPoints>
    <TimeSeriesDataPoint>
      <HistorianID>1</HistorianID> 
      <Time>21-Aug-2009 14:31:56.176</Time> 
      <Value>60.0272522</Value> 
      <Quality>Good</Quality> 
    </TimeSeriesDataPoint>
    <TimeSeriesDataPoint>
      <HistorianID>2</HistorianID> 
      <Time>21-Aug-2009 14:31:56.210</Time> 
      <Value>60.0283241</Value> 
      <Quality>Good</Quality> 
    </TimeSeriesDataPoint>
    <TimeSeriesDataPoint>
      <HistorianID>3</HistorianID> 
      <Time>21-Aug-2009 14:31:56.244</Time> 
      <Value>60.0418167</Value> 
      <Quality>Good</Quality> 
    </TimeSeriesDataPoint>
    <TimeSeriesDataPoint>
      <HistorianID>4</HistorianID> 
      <Time>21-Aug-2009 14:31:56.278</Time> 
      <Value>60.0049438</Value> 
      <Quality>Good</Quality> 
    </TimeSeriesDataPoint>
    <TimeSeriesDataPoint>
      <HistorianID>5</HistorianID> 
      <Time>21-Aug-2009 14:31:56.312</Time> 
      <Value>59.9982834</Value> 
      <Quality>Good</Quality> 
    </TimeSeriesDataPoint>
  </TimeSeriesDataPoints>
</TimeSeriesData>
```
 This is the output for SerializableTimeSeriesData serialized using <a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">DataContractJsonSerializer</a>: 
```
{
  "TimeSeriesDataPoints":
    [{"HistorianID":1,
      "Time":"21-Aug-2009 14:37:04.804",
      "Value":59.9637527,
      "Quality":29},
     {"HistorianID":2,
      "Time":"21-Aug-2009 14:37:04.838",
      "Value":60.0154762,
      "Quality":29},
     {"HistorianID":3,
      "Time":"21-Aug-2009 14:37:04.872",
      "Value":59.977684,
      "Quality":29},
     {"HistorianID":3,
      "Time":"21-Aug-2009 14:37:04.906",
      "Value":59.97335,
      "Quality":29},
     {"HistorianID":5,
      "Time":"21-Aug-2009 14:37:04.940",
      "Value":59.974678,
      "Quality":29}]
}
```


## See Also


#### Reference
<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br /><a href="T_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint">GSF.Historian.DataServices.SerializableTimeSeriesDataPoint</a><br /><a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">System.Xml.Serialization.XmlSerializer</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ms405768" target="_blank">System.Runtime.Serialization.DataContractSerializer</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">System.Runtime.Serialization.Json.DataContractJsonSerializer</a><br />
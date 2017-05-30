# SerializableTimeSeriesDataPoint Class
 

Represents a time-series data-point that can be serialized using <a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">XmlSerializer</a>, <a href="http://msdn2.microsoft.com/en-us/library/ms405768" target="_blank">DataContractSerializer</a> or <a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">DataContractJsonSerializer</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.DataServices.SerializableTimeSeriesDataPoint<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/0th2hysa" target="_blank">XmlTypeAttribute</a>("TimeSeriesDataPoint")]
[<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>(Name = "TimeSeriesDataPoint", Namespace = "")]
public class SerializableTimeSeriesDataPoint
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/0th2hysa" target="_blank">XmlTypeAttribute</a>("TimeSeriesDataPoint")>
<<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>(Name := "TimeSeriesDataPoint", Namespace := "")>
Public Class SerializableTimeSeriesDataPoint
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/0th2hysa" target="_blank">XmlTypeAttribute</a>(L"TimeSeriesDataPoint")]
[<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>(Name = L"TimeSeriesDataPoint", Namespace = L"")]
public ref class SerializableTimeSeriesDataPoint
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/0th2hysa" target="_blank">XmlTypeAttribute</a>("TimeSeriesDataPoint")>]
[<<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>(Name = "TimeSeriesDataPoint", Namespace = "")>]
type SerializableTimeSeriesDataPoint =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.DataServices.SerializableTimeSeriesDataPoint = function();

Type.createClass(
	'GSF.Historian.DataServices.SerializableTimeSeriesDataPoint');
```

The SerializableTimeSeriesDataPoint type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint__ctor">SerializableTimeSeriesDataPoint()</a></td><td>
Initializes a new instance of the SerializableTimeSeriesDataPoint class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint__ctor_1">SerializableTimeSeriesDataPoint(IDataPoint)</a></td><td>
Initializes a new instance of the SerializableTimeSeriesDataPoint class.</td></tr></table>&nbsp;
<a href="#serializabletimeseriesdatapoint-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint_HistorianID">HistorianID</a></td><td>
Gets or sets the <a href="P_GSF_Historian_IDataPoint_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint_Quality">Quality</a></td><td>
Gets or sets the <a href="P_GSF_Historian_IDataPoint_Quality">Quality</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint_Time">Time</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> representation of <a href="P_GSF_Historian_IDataPoint_Time">Time</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint_Value">Value</a></td><td>
Gets or sets the <a href="P_GSF_Historian_IDataPoint_Value">Value</a>.</td></tr></table>&nbsp;
<a href="#serializabletimeseriesdatapoint-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_SerializableTimeSeriesDataPoint_Deflate">Deflate</a></td><td>
Returns an <a href="T_GSF_Historian_IDataPoint">IDataPoint</a> object for this SerializableTimeSeriesDataPoint.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
<a href="#serializabletimeseriesdatapoint-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#serializabletimeseriesdatapoint-class">Back to Top</a>

## Examples
This is the output for SerializableTimeSeriesDataPoint serialized using <a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">XmlSerializer</a>: 
```
<?xml version="1.0"?>
<TimeSeriesDataPoint xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" 
  HistorianID="1" Time="2009-08-21 14:21:23.236" Value="60.0419579" Quality="Good" />
```
 This is the output for SerializableTimeSeriesDataPoint serialized using <a href="http://msdn2.microsoft.com/en-us/library/ms405768" target="_blank">DataContractSerializer</a>: 
```
<TimeSeriesDataPoint xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
  <HistorianID>1</HistorianID>
  <Time>2009-08-21 14:21:54.612</Time>
  <Value>60.025547</Value>
  <Quality>Good</Quality>
</TimeSeriesDataPoint>
```
 This is the output for SerializableTimeSeriesDataPoint serialized using <a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">DataContractJsonSerializer</a>: 
```
{
  "HistorianID":1,
  "Time":"2009-08-21 14:22:26.971",
  "Value":59.9974136,
  "Quality":29
}
```


## See Also


#### Reference
<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br /><a href="T_GSF_Historian_IDataPoint">GSF.Historian.IDataPoint</a><br /><a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">System.Xml.Serialization.XmlSerializer</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ms405768" target="_blank">System.Runtime.Serialization.DataContractSerializer</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">System.Runtime.Serialization.Json.DataContractJsonSerializer</a><br />
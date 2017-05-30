# SerializableMetadata Class
 

Represents a container for <a href="T_GSF_Historian_DataServices_SerializableMetadataRecord">SerializableMetadataRecord</a>s that can be serialized using <a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">XmlSerializer</a> or <a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">DataContractJsonSerializer</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Historian.DataServices.SerializableMetadata<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/0th2hysa" target="_blank">XmlTypeAttribute</a>("Metadata")]
[<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>(Name = "Metadata", Namespace = "")]
public class SerializableMetadata
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/0th2hysa" target="_blank">XmlTypeAttribute</a>("Metadata")>
<<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>(Name := "Metadata", Namespace := "")>
Public Class SerializableMetadata
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/0th2hysa" target="_blank">XmlTypeAttribute</a>(L"Metadata")]
[<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>(Name = L"Metadata", Namespace = L"")]
public ref class SerializableMetadata
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/0th2hysa" target="_blank">XmlTypeAttribute</a>("Metadata")>]
[<<a href="http://msdn2.microsoft.com/en-us/library/ms585243" target="_blank">DataContractAttribute</a>(Name = "Metadata", Namespace = "")>]
type SerializableMetadata =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.DataServices.SerializableMetadata = function();

Type.createClass(
	'GSF.Historian.DataServices.SerializableMetadata');
```

The SerializableMetadata type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_SerializableMetadata__ctor">SerializableMetadata()</a></td><td>
Initializes a new instance of the SerializableMetadata class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_SerializableMetadata__ctor_1">SerializableMetadata(MetadataFile)</a></td><td>
Initializes a new instance of the SerializableMetadata class.</td></tr></table>&nbsp;
<a href="#serializablemetadata-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataServices_SerializableMetadata_MetadataRecords">MetadataRecords</a></td><td>
Gets or sets the <a href="T_GSF_Historian_DataServices_SerializableMetadataRecord">SerializableMetadataRecord</a>s contained in the SerializableMetadata.</td></tr></table>&nbsp;
<a href="#serializablemetadata-class">Back to Top</a>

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
<a href="#serializablemetadata-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#serializablemetadata-class">Back to Top</a>

## Examples
This is the output for SerializableMetadata serialized using <a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">XmlSerializer</a>: 
```
<?xml version="1.0" encoding="utf-8" ?> 
<Metadata xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <MetadataRecords>
    <MetadataRecord HistorianID="1" DataType="0" Name="TVA_CORD-BUS2:ABBV" Synonym1="4-PM1" Synonym2="VPHM" Synonym3="" 
      Description="Cordova ABB-521 500 kV Bus 2 Positive Sequence Voltage Magnitude" HardwareInfo="ABB RES521" Remarks="" 
      PlantCode="P1" UnitNumber="1" SystemName="CORD" SourceID="3" Enabled="true" ScanRate="0.0333333351" CompressionMinTime="0" 
      CompressionMaxTime="0" EngineeringUnits="Volts" LowWarning="475000" HighWarning="525000" LowAlarm="450000" HighAlarm="550000" 
      LowRange="475000" HighRange="525000" CompressionLimit="0" ExceptionLimit="0" DisplayDigits="7" SetDescription="" ClearDescription="" 
      AlarmState="0" ChangeSecurity="5" AccessSecurity="0" StepCheck="false" AlarmEnabled="false" AlarmFlags="0" AlarmDelay="0" AlarmToFile="false" 
      AlarmByEmail="false" AlarmByPager="false" AlarmByPhone="false" AlarmEmails="" AlarmPagers="" AlarmPhones="" /> 
  </MetadataRecords>
</Metadata>
```
 This is the output for SerializableMetadata serialized using <a href="http://msdn2.microsoft.com/en-us/library/ms405768" target="_blank">DataContractSerializer</a>: 
```
<Metadata xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
  <MetadataRecords>
    <MetadataRecord>
      <HistorianID>1</HistorianID> 
      <DataType>0</DataType> 
      <Name>TVA_CORD-BUS2:ABBV</Name> 
      <Synonym1>4-PM1</Synonym1> 
      <Synonym2>VPHM</Synonym2> 
      <Synonym3 /> 
      <Description>Cordova ABB-521 500 kV Bus 2 Positive Sequence Voltage Magnitude</Description> 
      <HardwareInfo>ABB RES521</HardwareInfo> 
      <Remarks /> 
      <PlantCode>P1</PlantCode> 
      <UnitNumber>1</UnitNumber> 
      <SystemName>CORD</SystemName> 
      <SourceID>3</SourceID> 
      <Enabled>true</Enabled> 
      <ScanRate>0.0333333351</ScanRate> 
      <CompressionMinTime>0</CompressionMinTime> 
      <CompressionMaxTime>0</CompressionMaxTime> 
      <EngineeringUnits>Volts</EngineeringUnits> 
      <LowWarning>475000</LowWarning> 
      <HighWarning>525000</HighWarning> 
      <LowAlarm>450000</LowAlarm> 
      <HighAlarm>550000</HighAlarm> 
      <LowRange>475000</LowRange> 
      <HighRange>525000</HighRange> 
      <CompressionLimit>0</CompressionLimit> 
      <ExceptionLimit>0</ExceptionLimit> 
      <DisplayDigits>7</DisplayDigits> 
      <SetDescription /> 
      <ClearDescription /> 
      <AlarmState>0</AlarmState> 
      <ChangeSecurity>5</ChangeSecurity> 
      <AccessSecurity>0</AccessSecurity> 
      <StepCheck>false</StepCheck> 
      <AlarmEnabled>false</AlarmEnabled> 
      <AlarmFlags>0</AlarmFlags> 
      <AlarmDelay>0</AlarmDelay> 
      <AlarmToFile>false</AlarmToFile> 
      <AlarmByEmail>false</AlarmByEmail> 
      <AlarmByPager>false</AlarmByPager> 
      <AlarmByPhone>false</AlarmByPhone> 
      <AlarmEmails /> 
      <AlarmPagers /> 
      <AlarmPhones /> 
    </MetadataRecord>
  </MetadataRecords>
</Metadata>
```
 This is the output for SerializableMetadata serialized using <a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">DataContractJsonSerializer</a>: 
```
{
  "MetadataRecords":
    [{"HistorianID":1,
      "DataType":0,
      "Name":"TVA_CORD-BUS2:ABBV",
      "Synonym1":"4-PM1",
      "Synonym2":"VPHM",
      "Synonym3":"",
      "Description":"Cordova ABB-521 500 kV Bus 2 Positive Sequence Voltage Magnitude",
      "HardwareInfo":"ABB RES521",
      "Remarks":"",
      "PlantCode":"P1",
      "UnitNumber":1,
      "SystemName":"CORD",
      "SourceID":3,
      "Enabled":true,
      "ScanRate":0.0333333351,
      "CompressionMinTime":0,
      "CompressionMaxTime":0,
      "EngineeringUnits":"Volts",
      "LowWarning":475000,
      "HighWarning":525000,
      "LowAlarm":450000,
      "HighAlarm":550000,
      "LowRange":475000,
      "HighRange":525000,
      "CompressionLimit":0,
      "ExceptionLimit":0,
      "DisplayDigits":7,
      "SetDescription":"",
      "ClearDescription":"",
      "AlarmState":0,
      "ChangeSecurity":5,
      "AccessSecurity":0,
      "StepCheck":false,
      "AlarmEnabled":false,
      "AlarmFlags":0,
      "AlarmDelay":0,
      "AlarmToFile":false,
      "AlarmByEmail":false,
      "AlarmByPager":false,
      "AlarmByPhone":false,
      "AlarmEmails":"",
      "AlarmPagers":"",
      "AlarmPhones":""}]
}
```


## See Also


#### Reference
<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br /><a href="T_GSF_Historian_Files_MetadataFile">GSF.Historian.Files.MetadataFile</a><br /><a href="T_GSF_Historian_DataServices_SerializableMetadataRecord">GSF.Historian.DataServices.SerializableMetadataRecord</a><br /><a href="http://msdn2.microsoft.com/en-us/library/swxzdhc0" target="_blank">System.Xml.Serialization.XmlSerializer</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ms405768" target="_blank">System.Runtime.Serialization.DataContractSerializer</a><br /><a href="http://msdn2.microsoft.com/en-us/library/bb908432" target="_blank">System.Runtime.Serialization.Json.DataContractJsonSerializer</a><br />
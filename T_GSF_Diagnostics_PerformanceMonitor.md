# PerformanceMonitor Class
 

Represents a process performance monitor that operates similar to the Windows Performance Monitor utility that can be used to monitor system performance.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Diagnostics.PerformanceMonitor<br />
**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class PerformanceMonitor : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**VB**<br />
``` VB
Public Class PerformanceMonitor
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**C++**<br />
``` C++
public ref class PerformanceMonitor : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**F#**<br />
``` F#
type PerformanceMonitor =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.PerformanceMonitor = function();

Type.createClass(
	'GSF.Diagnostics.PerformanceMonitor',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>);
```

The PerformanceMonitor type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor__ctor">PerformanceMonitor()</a></td><td>
Initializes a new instance of the PerformanceMonitor class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor__ctor_1">PerformanceMonitor(Double, Boolean)</a></td><td>
Initializes a new instance of the PerformanceMonitor class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor__ctor_2">PerformanceMonitor(String, Boolean)</a></td><td>
Initializes a new instance of the PerformanceMonitor class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor__ctor_3">PerformanceMonitor(String, Double, Boolean)</a></td><td>
Initializes a new instance of the PerformanceMonitor class.</td></tr></table>&nbsp;
<a href="#performancemonitor-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_Counters">Counters</a></td><td>
Gets a read-only list of the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> objects monitored by the PerformanceMonitor object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_CPUUsage">CPUUsage</a></td><td>
Gets the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> that monitors the processor utilization of the monitored process.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_HandleCount">HandleCount</a></td><td>
Gets the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> that monitors the total number of handles currently open by the monitored process.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_IOActivity">IOActivity</a></td><td>
Gets the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> that monitors the rate at which the monitored process is issuing read and write I/O operations.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_IOUsage">IOUsage</a></td><td>
Gets the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> that monitors the rate at which the monitored process is issuing bytes to I/O operations that do not involve data such as control operations.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_IPDataReceiveRate">IPDataReceiveRate</a></td><td>
Gets the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> that monitors the IP based datagrams received / second of the system.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_IPDataSendRate">IPDataSendRate</a></td><td>
Gets the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> that monitors the IP based datagrams sent / second of the system.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_LifetimeStatus">LifetimeStatus</a></td><td>
Gets the lifetime status statistics of the PerformanceMonitor object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_MemoryUsage">MemoryUsage</a></td><td>
Gets the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> that monitors the memory utilization of the monitored process.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_Name">Name</a></td><td>
Gets the friendly name of the PerformanceMonitor object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_ProcessName">ProcessName</a></td><td>
Gets or sets the name of the <a href="http://msdn2.microsoft.com/en-us/library/ccf1tfx0" target="_blank">Process</a> to be monitored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_SamplingInterval">SamplingInterval</a></td><td>
Gets or sets the interval, in milliseconds, at which the <a href="P_GSF_Diagnostics_PerformanceMonitor_Counters">Counters</a> are to be sampled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_Status">Status</a></td><td>
Gets the current status of the PerformanceMonitor object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_ThreadCount">ThreadCount</a></td><td>
Gets the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> that monitors the number of threads currently active in the monitored process.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceMonitor_ThreadingContentionRate">ThreadingContentionRate</a></td><td>
Gets the <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> that monitors the .NET threading contention rate / second of the process.</td></tr></table>&nbsp;
<a href="#performancemonitor-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_AddCounter">AddCounter(PerformanceCounter)</a></td><td>
Adds a <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> to be monitored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_AddCounter_1">AddCounter(String, String, String)</a></td><td>
Adds a <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> to be monitored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_AddCounter_2">AddCounter(String, String, String, String)</a></td><td>
Adds a <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> to be monitored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_AddCounter_3">AddCounter(String, String, String, String, String)</a></td><td>
Adds a <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> to be monitored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_AddCounter_4">AddCounter(String, String, String, String, String, Single, Boolean)</a></td><td>
Adds a <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> to be monitored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_Dispose">Dispose()</a></td><td>
Releases all the resources used by the PerformanceMonitor object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the PerformanceMonitor object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the PerformanceMonitor object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_FindCounter">FindCounter(String)</a></td><td>
Returns a <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> object matching the specified counter name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_FindCounter_1">FindCounter(String, String)</a></td><td>
Returns a <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> object matching the specified counter name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_FindCounters">FindCounters(String)</a></td><td>
Returns <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> array matching the specified counter name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_FindCounters_1">FindCounters(String, String)</a></td><td>
Returns <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> array matching the specified counter name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_RemoveCounter">RemoveCounter</a></td><td>
Removes a <a href="T_GSF_Diagnostics_PerformanceCounter">PerformanceCounter</a> being monitored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceMonitor_SampleCounters">SampleCounters</a></td><td>
Sample all defined counters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#performancemonitor-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Diagnostics_PerformanceMonitor_DefaultSamplingInterval">DefaultSamplingInterval</a></td><td>
Default interval for sampling the <a href="P_GSF_Diagnostics_PerformanceMonitor_Counters">Counters</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Diagnostics_PerformanceMonitor_ThreadPoolCountersCategoryName">ThreadPoolCountersCategoryName</a></td><td>
Name of the custom thread pool counters category.</td></tr></table>&nbsp;
<a href="#performancemonitor-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#performancemonitor-class">Back to Top</a>

## Examples
This example shows how to use PerformanceMonitor for monitoring application performance: 
```
using System;
using System.Threading;
using GSF.Diagnostics;

class Program
{
    static void Main(string[] args)
    {
        PerformanceMonitor perfMon = new PerformanceMonitor();
        while (true)
        {
            // Display process performance.
            Thread.Sleep(5000);
            Console.WriteLine("");
            Console.Write(perfMon.Status);
        }
    }
}
```


## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br /><a href="T_GSF_Diagnostics_PerformanceCounter">GSF.Diagnostics.PerformanceCounter</a><br />
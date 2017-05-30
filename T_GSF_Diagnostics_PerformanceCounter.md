# PerformanceCounter Class
 

Represents an extension of the basic <a href="http://msdn2.microsoft.com/en-us/library/3t90y2y1" target="_blank">PerformanceCounter</a> providing additional statistical logic.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Diagnostics.PerformanceCounter<br />
**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class PerformanceCounter : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Class PerformanceCounter
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class PerformanceCounter : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type PerformanceCounter =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.PerformanceCounter = function();

Type.createClass(
	'GSF.Diagnostics.PerformanceCounter',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The PerformanceCounter type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceCounter__ctor">PerformanceCounter(String, String, String)</a></td><td>
Initializes a new instance of the PerformanceCounter class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceCounter__ctor_1">PerformanceCounter(String, String, String, String)</a></td><td>
Initializes a new instance of the PerformanceCounter class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceCounter__ctor_2">PerformanceCounter(String, String, String, String, String)</a></td><td>
Initializes a new instance of the PerformanceCounter class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceCounter__ctor_3">PerformanceCounter(String, String, String, String, String, Single, Boolean)</a></td><td>
Initializes a new instance of the PerformanceCounter class.</td></tr></table>&nbsp;
<a href="#performancecounter-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_AliasName">AliasName</a></td><td>
Gets or sets an alias name for the PerformanceCounter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_AverageValue">AverageValue</a></td><td>
Gets the average value from the samples of the <a href="P_GSF_Diagnostics_PerformanceCounter_BaseCounter">BaseCounter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_BaseCounter">BaseCounter</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/3t90y2y1" target="_blank">PerformanceCounter</a> object that this PerformanceCounter objects wraps.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_LastValue">LastValue</a></td><td>
Gets the last sample value from the samples of the <a href="P_GSF_Diagnostics_PerformanceCounter_BaseCounter">BaseCounter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_LifetimeAverageValue">LifetimeAverageValue</a></td><td>
Gets the average sample value over the entire lifetime of the <a href="P_GSF_Diagnostics_PerformanceCounter_BaseCounter">BaseCounter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_LifetimeMaximumValue">LifetimeMaximumValue</a></td><td>
Gets the maximum sample value over the entire lifetime of the <a href="P_GSF_Diagnostics_PerformanceCounter_BaseCounter">BaseCounter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_LifetimeSampleCount">LifetimeSampleCount</a></td><td>
Gets the total values sampled over the entire lifetime of the <a href="P_GSF_Diagnostics_PerformanceCounter_BaseCounter">BaseCounter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_MaximumValue">MaximumValue</a></td><td>
Gets the maximum sample value from the samples of the <a href="P_GSF_Diagnostics_PerformanceCounter_BaseCounter">BaseCounter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_MinimumValue">MinimumValue</a></td><td>
Gets the minimum sample value from the samples of the <a href="P_GSF_Diagnostics_PerformanceCounter_BaseCounter">BaseCounter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_Samples">Samples</a></td><td>
Gets a list of sampled values from the <a href="P_GSF_Diagnostics_PerformanceCounter_BaseCounter">BaseCounter</a></td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_SamplingWindow">SamplingWindow</a></td><td>
Gets or sets the number of samples to use to determine the <a href="P_GSF_Diagnostics_PerformanceCounter_LastValue">LastValue</a>, <a href="P_GSF_Diagnostics_PerformanceCounter_MinimumValue">MinimumValue</a>, <a href="P_GSF_Diagnostics_PerformanceCounter_MaximumValue">MaximumValue</a> and <a href="P_GSF_Diagnostics_PerformanceCounter_AverageValue">AverageValue</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_ValueDivisor">ValueDivisor</a></td><td>
Gets or sets the divisor to be applied to the <a href="P_GSF_Diagnostics_PerformanceCounter_LastValue">LastValue</a>, <a href="P_GSF_Diagnostics_PerformanceCounter_MinimumValue">MinimumValue</a>, <a href="P_GSF_Diagnostics_PerformanceCounter_MaximumValue">MaximumValue</a> and <a href="P_GSF_Diagnostics_PerformanceCounter_AverageValue">AverageValue</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_PerformanceCounter_ValueUnit">ValueUnit</a></td><td>
Gets or sets the measurement unit of <a href="P_GSF_Diagnostics_PerformanceCounter_LastValue">LastValue</a>, <a href="P_GSF_Diagnostics_PerformanceCounter_MinimumValue">MinimumValue</a>, <a href="P_GSF_Diagnostics_PerformanceCounter_MaximumValue">MaximumValue</a> and <a href="P_GSF_Diagnostics_PerformanceCounter_AverageValue">AverageValue</a></td></tr></table>&nbsp;
<a href="#performancecounter-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceCounter_Dispose">Dispose()</a></td><td>
Releases all the resources used by the PerformanceCounter object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Diagnostics_PerformanceCounter_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the PerformanceCounter object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Diagnostics_PerformanceCounter_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the PerformanceCounter object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceCounter_Reset">Reset</a></td><td>
Resets the PerformanceCounter object to its initial state.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_PerformanceCounter_Sample">Sample</a></td><td>
Obtains a sample value from the <a href="P_GSF_Diagnostics_PerformanceCounter_BaseCounter">BaseCounter</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#performancecounter-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Diagnostics_PerformanceCounter_DefaultSamplingWindow">DefaultSamplingWindow</a></td><td>
Default number of samples over which statistical values are to be calculated.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Diagnostics_PerformanceCounter_DefaultValueDivisor">DefaultValueDivisor</a></td><td>
Default divisor to be applied to the statistical value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Diagnostics_PerformanceCounter_DefaultValueUnit">DefaultValueUnit</a></td><td>
Default measurement unit of the statistical values.</td></tr></table>&nbsp;
<a href="#performancecounter-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#performancecounter-class">Back to Top</a>

## Examples
This example shows how to create a performance counter for processor utilization: 
```
using System;
using System.Threading;
using GSF.Diagnostics;

class Program
{
    static void Main(string[] args)
    {
        PerformanceCounter counter = new PerformanceCounter("Processor", "% Processor Time", "_Total");
        while (true)
        {
            Thread.Sleep(1000);
            counter.Sample();
            Console.WriteLine(string.Format("Last value: {0}", counter.LastValue));
            Console.WriteLine(string.Format("Minimum value: {0}", counter.MinimumValue));
            Console.WriteLine(string.Format("Maximum value: {0}", counter.MaximumValue));
            Console.WriteLine(string.Format("Average value: {0}", counter.AverageValue));
            Console.WriteLine(new string('-', 30));
        }
    }
}
```


## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />
# DTMF Class
 

Dual Tone Multi-Frequency Class.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Media.Sound.DTMF<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Media_Sound_TouchTone">GSF.Media.Sound.TouchTone</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Media_Sound">GSF.Media.Sound</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class DTMF
```

**VB**<br />
``` VB
Public Class DTMF
```

**C++**<br />
``` C++
public ref class DTMF
```

**F#**<br />
``` F#
type DTMF =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Media.Sound.DTMF = function();

Type.createClass(
	'GSF.Media.Sound.DTMF');
```

The DTMF type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Sound_DTMF__ctor">DTMF()</a></td><td>
Constructs a new DTMF.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Sound_DTMF__ctor_1">DTMF(Double, Double, Double)</a></td><td>
Constructs a new DTMF using specified parameters.</td></tr></table>&nbsp;
<a href="#dtmf-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Media_Sound_DTMF_BusySignal">BusySignal</a></td><td>
Gets the DTMF instances representing a telephone busy signal.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Media_Sound_DTMF_DialTone">DialTone</a></td><td>
Gets the DTMF instance representing a telephone dial tone.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Media_Sound_DTMF_EmergencyBroadcastSystemAlert">EmergencyBroadcastSystemAlert</a></td><td>
Gets the DTMF instance representing the Emergency Broadcast System alert tone.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Media_Sound_DTMF_OffHook">OffHook</a></td><td>
Gets the DTMF instances representing a telephone off-the-hook signal.</td></tr></table>&nbsp;
<a href="#dtmf-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Sound_DTMF_ComputeFrequencies">ComputeFrequencies</a></td><td>
Computes a dual-tone multi-frequency sound for the given DTMF information and time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Sound_DTMF_Generate">Generate(WaveFile, DTMF, Double)</a></td><td>
Generates the specified dual-tone multi-frequency storing it in the specified <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Sound_DTMF_Generate_2">Generate(WaveFile, DTMF[], Double)</a></td><td>
Generates a single instance of each of the specified dual-tone multi-frequencies storing them in the specified <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Sound_DTMF_Generate_1">Generate(WaveFile, DTMF, Double, Int32)</a></td><td>
Generates the specified dual-tone multi-frequency *repeatCount* times storing it in the specified <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Sound_DTMF_Generate_3">Generate(WaveFile, DTMF[], Double, Int32)</a></td><td>
Generates the specified dual-tone multi-frequencies *repeatCount* times storing them in the specified <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#dtmf-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Media_Sound_DTMF_Duration">Duration</a></td><td>
Frequency duration, in seconds, of DTMF.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Media_Sound_DTMF_HighFrequency">HighFrequency</a></td><td>
High frequency of DTMF.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Media_Sound_DTMF_LowFrequency">LowFrequency</a></td><td>
Low frequency of DTMF.</td></tr></table>&nbsp;
<a href="#dtmf-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#dtmf-class">Back to Top</a>

## Examples
This example generates some familiar dual tone multi-frequency sounds and plays them over the computer's speakers: 
```
using System;
using GSF.Media;
using GSF.Media.Sound;

static class Program
{
    static void Main()
    {
        WaveFile waveFile = new WaveFile(SampleRate.Hz8000, BitsPerSample.Bits16, DataChannels.Mono);
        double volume = 0.25D;  // Set volume of tones to 25% of maximum
        DTMF tone;

        // Get the dial tone dual-frequencies
        tone = DTMF.DialTone;

        // Change the duration of the dial-tone to 3 seconds
        tone.Duration = 3.0D;

        // Generate a dial tone
        DTMF.Generate(waveFile, tone, volume);

        // Generate a busy-signal tone, repeat four times
        DTMF.Generate(waveFile, DTMF.BusySignal, volume, 4);

        // Generate an off-the-hook tone, repeat eight times
        DTMF.Generate(waveFile, DTMF.OffHook, volume, 8);

        // Get the EBS Alert dual-frequencies
        tone = DTMF.EmergencyBroadcastSystemAlert;

        // The official duration of an EBS Alert is 22.5 seconds, but
        // the noise is rather annoying - so we set it to 4 seconds
        tone.Duration = 4.0D;

        // Generate the EBS Alert noise
        DTMF.Generate(waveFile, tone, volume);

        // Play all the generated tones
        waveFile.Play();

        Console.ReadKey();
    }
}
```


## See Also


#### Reference
<a href="N_GSF_Media_Sound">GSF.Media.Sound Namespace</a><br />
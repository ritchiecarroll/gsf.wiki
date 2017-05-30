# TouchTone Class
 

Touch tone generator.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Media_Sound_DTMF">GSF.Media.Sound.DTMF</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Media.Sound.TouchTone<br />
**Namespace:**&nbsp;<a href="N_GSF_Media_Sound">GSF.Media.Sound</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class TouchTone : <a href="T_GSF_Media_Sound_DTMF">DTMF</a>
```

**VB**<br />
``` VB
Public Class TouchTone
	Inherits <a href="T_GSF_Media_Sound_DTMF">DTMF</a>
```

**C++**<br />
``` C++
public ref class TouchTone : public <a href="T_GSF_Media_Sound_DTMF">DTMF</a>
```

**F#**<br />
``` F#
type TouchTone =  
    class
        inherit <a href="T_GSF_Media_Sound_DTMF">DTMF</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Media.Sound.TouchTone = function();

Type.createClass(
	'GSF.Media.Sound.TouchTone',
	<a href="T_GSF_Media_Sound_DTMF">GSF.Media.Sound.DTMF</a>);
```

The TouchTone type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Sound_TouchTone__ctor_1">TouchTone(Char)</a></td><td>
Constructs a new TouchTone for specified touch tone key character.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Sound_TouchTone__ctor_2">TouchTone(Int32)</a></td><td>
Constructs a new TouchTone for specified touch tone key number.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Media_Sound_TouchTone__ctor">TouchTone(TouchToneKey)</a></td><td>
Constructs a new TouchTone for specified touch tone key.</td></tr></table>&nbsp;
<a href="#touchtone-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Sound_TouchTone_GetTouchTones">GetTouchTones(String)</a></td><td>
Get array of touch tones for given string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Sound_TouchTone_GetTouchTones_1">GetTouchTones(String, Double, Double)</a></td><td>
Get array of touch tones for given string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Sound_TouchTone_Parse">Parse</a></td><td>
Converts the character representation of a touch tone key into an instance of the TouchTone class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Media_Sound_TouchTone_TryParse">TryParse</a></td><td>
Converts the character representation of a touch tone key into an instance of the TouchTone class. A return value indicates whether the conversion succeeded.</td></tr></table>&nbsp;
<a href="#touchtone-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Sound_TouchTone_DefaultInterKeyPause">DefaultInterKeyPause</a></td><td>
Default duration, in seconds, of pause between touch tones.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Sound_TouchTone_DefaultKeyDuration">DefaultKeyDuration</a></td><td>
Default duration, in seconds, of touch tones.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Media_Sound_DTMF_Duration">Duration</a></td><td>
Frequency duration, in seconds, of <a href="T_GSF_Media_Sound_DTMF">DTMF</a>.
 (Inherited from <a href="T_GSF_Media_Sound_DTMF">DTMF</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Media_Sound_DTMF_HighFrequency">HighFrequency</a></td><td>
High frequency of <a href="T_GSF_Media_Sound_DTMF">DTMF</a>.
 (Inherited from <a href="T_GSF_Media_Sound_DTMF">DTMF</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Media_Sound_DTMF_LowFrequency">LowFrequency</a></td><td>
Low frequency of <a href="T_GSF_Media_Sound_DTMF">DTMF</a>.
 (Inherited from <a href="T_GSF_Media_Sound_DTMF">DTMF</a>.)</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Media_Sound_TouchTone_ValidTouchTones">ValidTouchTones</a></td><td>
Valid touch tone keys.</td></tr></table>&nbsp;
<a href="#touchtone-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#touchtone-class">Back to Top</a>

## Examples
This example will "dial a phone number" over the computer's speakers: 
```
using System;
using GSF.Media;
using GSF.Media.Sound;

static class Program
{
    static void Main()
    {
        WaveFile waveFile = new WaveFile(SampleRate.Hz8000, BitsPerSample.Bits16, DataChannels.Mono);
        double volume = 0.25D;  // Set volume of TouchTone to 25% of maximum
        string phoneNumber = "9, 1 (535) 217-1631";

        // Generate touch tones for specified phone number
        DTMF.Generate(waveFile, TouchTone.GetTouchTones(phoneNumber), volume);

        Console.WriteLine("Dialing {0}...", phoneNumber);
        waveFile.Play();

        Console.ReadKey();
    }
}
```


## See Also


#### Reference
<a href="N_GSF_Media_Sound">GSF.Media.Sound Namespace</a><br />
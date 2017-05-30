# SampleRate Enumeration
 

Typical samples rates supported by wave files.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum SampleRate
```

**VB**<br />
``` VB
Public Enumeration SampleRate
```

**C++**<br />
``` C++
public enum class SampleRate
```

**F#**<br />
``` F#
type SampleRate
```

**JavaScript**<br />
``` JavaScript
GSF.Media.SampleRate = function();
GSF.Media.SampleRate.createEnum('GSF.Media.SampleRate', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Media.SampleRate.Hz8000">**Hz8000**</td><td>8000</td><td>8000 samples per second</td></tr><tr><td /><td target="F:GSF.Media.SampleRate.Hz11025">**Hz11025**</td><td>11025</td><td>11025 samples per second</td></tr><tr><td /><td target="F:GSF.Media.SampleRate.Hz12000">**Hz12000**</td><td>12000</td><td>12000 samples per second</td></tr><tr><td /><td target="F:GSF.Media.SampleRate.Hz16000">**Hz16000**</td><td>16000</td><td>16000 samples per second</td></tr><tr><td /><td target="F:GSF.Media.SampleRate.Hz22050">**Hz22050**</td><td>22050</td><td>22050 samples per second</td></tr><tr><td /><td target="F:GSF.Media.SampleRate.Hz24000">**Hz24000**</td><td>24000</td><td>24000 samples per second</td></tr><tr><td /><td target="F:GSF.Media.SampleRate.Hz32000">**Hz32000**</td><td>32000</td><td>32000 samples per second</td></tr><tr><td /><td target="F:GSF.Media.SampleRate.Hz44100">**Hz44100**</td><td>44100</td><td>44100 samples per second</td></tr><tr><td /><td target="F:GSF.Media.SampleRate.Hz48000">**Hz48000**</td><td>48000</td><td>48000 samples per second</td></tr></table>

## Remarks

Quantization of the analog waveform, or signal, is a real-time process operating over a continuous time-period which produces a “stream” of digital values. In order for the process to work you must define the rate at which new digital values are measured, or sampled, from the analog signal. The rate at which new values are measured is called the “sampling rate” (a.k.a., the sampling frequency).

Audio based Compact Discs use a sampling rate of 44,100 Hz; this means the the Nyquist frequency is 22,050 Hz (i.e., the upper bound on the highest frequency that the digital data can clearly represent without aliasing). This sample rate selection was no accident as the range of hearing for a healthy young person is approximately 20 to 20,000 Hz.

In plain English, higher sampling rates will equate to higher quality sound reproduction but anything above 44,100 Hz will not be perceived as better quality by normal human beings.


## See Also


#### Reference
<a href="N_GSF_Media">GSF.Media Namespace</a><br />
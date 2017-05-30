# WaveFile Constructor (Int32, Int16, Int16)
 

Creates a new empty in-memory wave file in Pulse Code Modulation (PCM) audio format.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public WaveFile(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sampleRate,
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> bitsPerSample,
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> channels
)
```

**VB**<br />
``` VB
Public Sub New ( 
	sampleRate As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	bitsPerSample As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>,
	channels As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
)
```

**C++**<br />
``` C++
public:
WaveFile(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sampleRate, 
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> bitsPerSample, 
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> channels
)
```

**F#**<br />
``` F#
new : 
        sampleRate : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        bitsPerSample : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> * 
        channels : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> -> WaveFile
```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFile = function(sampleRate, bitsPerSample, channels);
```


#### Parameters
&nbsp;<dl><dt>sampleRate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Desired sample rate (e.g., 44100).</dd><dt>bitsPerSample</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />Desired bits-per-sample (e.g., 16).</dd><dt>channels</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />Desired data channels (e.g., 2 for stereo).</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="Overload_GSF_Media_WaveFile__ctor">WaveFile Overload</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />
# WaveFormatChunk Constructor (Int32, Int16, Int16, UInt16)
 

Constructs a new <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a> using the specified audio parameters.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public WaveFormatChunk(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sampleRate,
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> bitsPerSample,
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> channels,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> audioFormat
)
```

**VB**<br />
``` VB
Public Sub New ( 
	sampleRate As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	bitsPerSample As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>,
	channels As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>,
	audioFormat As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
)
```

**C++**<br />
``` C++
public:
WaveFormatChunk(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sampleRate, 
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> bitsPerSample, 
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> channels, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> audioFormat
)
```

**F#**<br />
``` F#
new : 
        sampleRate : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        bitsPerSample : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> * 
        channels : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> * 
        audioFormat : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> WaveFormatChunk
```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFormatChunk = function(sampleRate, bitsPerSample, channels, audioFormat);
```


#### Parameters
&nbsp;<dl><dt>sampleRate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Sample rate for the <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a>.</dd><dt>bitsPerSample</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />Bits per sample for the <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a>.</dd><dt>channels</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">System.Int16</a><br />Audio channels for the <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a>.</dd><dt>audioFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />Audio format for the <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a>.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/ms143418" target="_blank">InvalidDataException</a></td><td>Invalid bit rate specified - wave file bit rates must be a multiple of 8.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk Class</a><br /><a href="Overload_GSF_Media_WaveFormatChunk__ctor">WaveFormatChunk Overload</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />
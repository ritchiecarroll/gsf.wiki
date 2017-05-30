# WaveFormatExtensible Constructor (UInt16, Speakers, Guid)
 

Creates a new <a href="T_GSF_Media_WaveFormatExtensible">WaveFormatExtensible</a> object based on the given settings.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public WaveFormatExtensible(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> sampleValue,
	<a href="T_GSF_Media_Speakers">Speakers</a> channelMask,
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> subFormat
)
```

**VB**<br />
``` VB
Public Sub New ( 
	sampleValue As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	channelMask As <a href="T_GSF_Media_Speakers">Speakers</a>,
	subFormat As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
)
```

**C++**<br />
``` C++
public:
WaveFormatExtensible(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> sampleValue, 
	<a href="T_GSF_Media_Speakers">Speakers</a> channelMask, 
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> subFormat
)
```

**F#**<br />
``` F#
new : 
        sampleValue : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        channelMask : <a href="T_GSF_Media_Speakers">Speakers</a> * 
        subFormat : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> WaveFormatExtensible
```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFormatExtensible = function(sampleValue, channelMask, subFormat);
```


#### Parameters
&nbsp;<dl><dt>sampleValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a> value representing the sample value.</dd><dt>channelMask</dt><dd>Type: <a href="T_GSF_Media_Speakers">GSF.Media.Speakers</a><br />A <a href="T_GSF_Media_Speakers">Speakers</a> object.</dd><dt>subFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> value.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Media_WaveFormatExtensible">WaveFormatExtensible Class</a><br /><a href="Overload_GSF_Media_WaveFormatExtensible__ctor">WaveFormatExtensible Overload</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />
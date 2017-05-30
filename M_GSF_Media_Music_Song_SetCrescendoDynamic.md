# Song.SetCrescendoDynamic Method 
 

Starts crescendo dynamic over the range of the specified number of beats.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SetCrescendoDynamic(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> totalBeats,
	<a href="T_GSF_Media_Music_Dynamic">Dynamic</a> endDynamic
)
```

**VB**<br />
``` VB
Public Sub SetCrescendoDynamic ( 
	totalBeats As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	endDynamic As <a href="T_GSF_Media_Music_Dynamic">Dynamic</a>
)
```

**C++**<br />
``` C++
public:
void SetCrescendoDynamic(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> totalBeats, 
	<a href="T_GSF_Media_Music_Dynamic">Dynamic</a> endDynamic
)
```

**F#**<br />
``` F#
member SetCrescendoDynamic : 
        totalBeats : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        endDynamic : <a href="T_GSF_Media_Music_Dynamic">Dynamic</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SetCrescendoDynamic(totalBeats, endDynamic);
```


#### Parameters
&nbsp;<dl><dt>totalBeats</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total number of beats overwhich to gradually increase volume.</dd><dt>endDynamic</dt><dd>Type: <a href="T_GSF_Media_Music_Dynamic">GSF.Media.Music.Dynamic</a><br />Desired volume when crescendo is complete.</dd></dl>

## Remarks
Current <a href="P_GSF_Media_Music_Song_Dynamic">Dynamic</a> is the starting dynamic which should be less than *endDynamic*.

## See Also


#### Reference
<a href="T_GSF_Media_Music_Song">Song Class</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />
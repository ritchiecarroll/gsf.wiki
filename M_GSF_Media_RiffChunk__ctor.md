# RiffChunk Constructor (RiffChunk, String)
 

Constructor for derived classes used to initialize and validate <a href="T_GSF_Media_RiffChunk">RiffChunk</a> properties.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected RiffChunk(
	<a href="T_GSF_Media_RiffChunk">RiffChunk</a> preRead,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> typeID
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	preRead As <a href="T_GSF_Media_RiffChunk">RiffChunk</a>,
	typeID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
RiffChunk(
	<a href="T_GSF_Media_RiffChunk">RiffChunk</a>^ preRead, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ typeID
)
```

**F#**<br />
``` F#
new : 
        preRead : <a href="T_GSF_Media_RiffChunk">RiffChunk</a> * 
        typeID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> RiffChunk
```

**JavaScript**<br />
``` JavaScript
GSF.Media.RiffChunk = function(preRead, typeID);
```


#### Parameters
&nbsp;<dl><dt>preRead</dt><dd>Type: <a href="T_GSF_Media_RiffChunk">GSF.Media.RiffChunk</a><br />Pre-parsed <a href="T_GSF_Media_RiffChunk">RiffChunk</a> header.</dd><dt>typeID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Expected type ID.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Media_RiffChunk">RiffChunk Class</a><br /><a href="Overload_GSF_Media_RiffChunk__ctor">RiffChunk Overload</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />
# IaonSession.ProcessingCompleteHandler Method 
 

Event handler for processing complete notifications from input adapters.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void ProcessingCompleteHandler(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> sender,
	<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a> e
)
```

**VB**<br />
``` VB
Public Overridable Sub ProcessingCompleteHandler ( 
	sender As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	e As <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>
)
```

**C++**<br />
``` C++
public:
virtual void ProcessingCompleteHandler(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ sender, 
	<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>^ e
)
```

**F#**<br />
``` F#
abstract ProcessingCompleteHandler : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        e : <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a> -> unit 
override ProcessingCompleteHandler : 
        sender : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        e : <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ProcessingCompleteHandler(sender, e);
```


#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Event source reference to input adapter that is reporting processing completion.</dd><dt>e</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">System.EventArgs</a><br />Event arguments for event, if any; otherwise <a href="http://msdn2.microsoft.com/en-us/library/0bh6st3a" target="_blank">Empty</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />
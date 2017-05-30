# LogEventPublisher.HasSubscribers Property 
 

Gets if this publisher has any subscribers to it. This does not have to be checked as messages won't route if there are not subscribers. This is mainly used to skip the code that would generate the data for the <a href="T_GSF_Diagnostics_LogMessage">LogMessage</a>.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> HasSubscribers { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property HasSubscribers As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> HasSubscribers {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
}
```

**F#**<br />
``` F#
member HasSubscribers : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_HasSubscribers();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />
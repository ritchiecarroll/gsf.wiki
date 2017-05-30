# IHostedHttpHandler.UseClientCache Property 
 

Determines if client cache should be enabled for rendered handler content.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseClientCache { get; }
```

**VB**<br />
``` VB
ReadOnly Property UseClientCache As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseClientCache {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
}
```

**F#**<br />
``` F#
abstract UseClientCache : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_UseClientCache();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
If rendered handler content does not change often, the server and client will use the <a href="M_GSF_Web_Hosting_IHostedHttpHandler_GetContentHash">GetContentHash(HttpRequestMessage)</a> to determine if the client needs to refresh the content.

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_IHostedHttpHandler">IHostedHttpHandler Interface</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br />
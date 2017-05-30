# CsvDownloadHandler.UseClientCache Property 
 

Determines if client cache should be enabled for rendered handler content.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model_Handlers">GSF.Web.Model.Handlers</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseClientCache { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property UseClientCache As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseClientCache {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () sealed;
}
```

**F#**<br />
``` F#
abstract UseClientCache : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
override UseClientCache : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_UseClientCache();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_Web_Hosting_IHostedHttpHandler_UseClientCache">IHostedHttpHandler.UseClientCache</a><br />

## Remarks
If rendered handler content does not change often, the server and client will use the <a href="M_GSF_Web_Hosting_IHostedHttpHandler_GetContentHash">GetContentHash(HttpRequestMessage)</a> to determine if the client needs to refresh the content.

## See Also


#### Reference
<a href="T_GSF_Web_Model_Handlers_CsvDownloadHandler">CsvDownloadHandler Class</a><br /><a href="N_GSF_Web_Model_Handlers">GSF.Web.Model.Handlers Namespace</a><br />
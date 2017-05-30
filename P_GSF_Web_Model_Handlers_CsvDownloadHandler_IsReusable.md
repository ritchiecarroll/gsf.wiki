# CsvDownloadHandler.IsReusable Property 
 

Gets a value indicating whether another request can use the <a href="http://msdn2.microsoft.com/en-us/library/7ezc17x8" target="_blank">IHttpHandler</a> instance.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model_Handlers">GSF.Web.Model.Handlers</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsReusable { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property IsReusable As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsReusable {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () sealed;
}
```

**F#**<br />
``` F#
abstract IsReusable : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
override IsReusable : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_IsReusable();

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the <a href="http://msdn2.microsoft.com/en-us/library/7ezc17x8" target="_blank">IHttpHandler</a> instance is reusable; otherwise, `false`.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/s9kb3fws" target="_blank">IHttpHandler.IsReusable</a><br />

## See Also


#### Reference
<a href="T_GSF_Web_Model_Handlers_CsvDownloadHandler">CsvDownloadHandler Class</a><br /><a href="N_GSF_Web_Model_Handlers">GSF.Web.Model.Handlers Namespace</a><br />
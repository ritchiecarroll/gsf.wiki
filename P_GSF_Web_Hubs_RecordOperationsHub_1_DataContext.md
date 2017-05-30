# RecordOperationsHub(*T*).DataContext Property 
 

Gets <a href="T_GSF_Web_Model_DataContext">DataContext</a> created for this <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a> instance.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Web_Model_DataContext">DataContext</a> DataContext { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property DataContext As <a href="T_GSF_Web_Model_DataContext">DataContext</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Web_Model_DataContext">DataContext</a>^ DataContext {
	<a href="T_GSF_Web_Model_DataContext">DataContext</a>^ get () sealed;
}
```

**F#**<br />
``` F#
abstract DataContext : <a href="T_GSF_Web_Model_DataContext">DataContext</a> with get
override DataContext : <a href="T_GSF_Web_Model_DataContext">DataContext</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_DataContext();

```


#### Property Value
Type: <a href="T_GSF_Web_Model_DataContext">DataContext</a>

#### Implements
<a href="P_GSF_Web_Hubs_IRecordOperationsHub_DataContext">IRecordOperationsHub.DataContext</a><br />

## Remarks
Primary key caches for data context table operations are cached per user session.

## See Also


#### Reference
<a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T) Class</a><br /><a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />
# AdapterLoader(*T*).Initialize Method (IEnumerable(Type))
 

Initializes the <a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Initialize(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>> adapterTypes
)
```

**VB**<br />
``` VB
Public Overridable Sub Initialize ( 
	adapterTypes As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>)
)
```

**C++**<br />
``` C++
public:
virtual void Initialize(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^>^ adapterTypes
)
```

**F#**<br />
``` F#
abstract Initialize : 
        adapterTypes : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>> -> unit 
override Initialize : 
        adapterTypes : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Initialize(adapterTypes);
```


#### Parameters
&nbsp;<dl><dt>adapterTypes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>)<br />Collection of adapter <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>s from which <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a> are to be created.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T) Class</a><br /><a href="Overload_GSF_Adapters_AdapterLoader_1_Initialize">Initialize Overload</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />
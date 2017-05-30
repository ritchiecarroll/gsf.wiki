# SettingsCollection Constructor (IEqualityComparer(String))
 

Initializes a new instance of the <a href="T_GSF_Collections_SettingsCollection">SettingsCollection</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SettingsCollection(
	<a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> comparer
)
```

**VB**<br />
``` VB
Public Sub New ( 
	comparer As <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)
)
```

**C++**<br />
``` C++
public:
SettingsCollection(
	<a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ comparer
)
```

**F#**<br />
``` F#
new : 
        comparer : <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> -> SettingsCollection
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.SettingsCollection = function(comparer);
```


#### Parameters
&nbsp;<dl><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The <a href="http://msdn2.microsoft.com/en-us/library/5hc8kytd" target="_blank">StringComparer</a> to use when comparing keys or null to use the default <a href="http://msdn2.microsoft.com/en-us/library/5hc8kytd" target="_blank">StringComparer</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Collections_SettingsCollection">SettingsCollection Class</a><br /><a href="Overload_GSF_Collections_SettingsCollection__ctor">SettingsCollection Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />
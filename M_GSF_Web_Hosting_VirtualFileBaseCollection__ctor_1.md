# VirtualFileBaseCollection Constructor (IEqualityComparer(String))
 

Initializes a new instance of the <a href="T_GSF_Web_Hosting_VirtualFileBaseCollection">VirtualFileBaseCollection</a> class that uses the specified equality comparer.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public VirtualFileBaseCollection(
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
VirtualFileBaseCollection(
	<a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ comparer
)
```

**F#**<br />
``` F#
new : 
        comparer : <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> -> VirtualFileBaseCollection
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.VirtualFileBaseCollection = function(comparer);
```


#### Parameters
&nbsp;<dl><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />The implementation of the <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> generic interface to use when comparing keys, or a null reference (`Nothing` in Visual Basic) to use the default equality comparer for the type of the key, obtained from <a href="http://msdn2.microsoft.com/en-us/library/ms224763" target="_blank">Default</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_VirtualFileBaseCollection">VirtualFileBaseCollection Class</a><br /><a href="Overload_GSF_Web_Hosting_VirtualFileBaseCollection__ctor">VirtualFileBaseCollection Overload</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_VirtualFileBaseCollection">GSF.Web.Hosting.VirtualFileBaseCollection</a><br />
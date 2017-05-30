# VirtualFileBaseCollection.GetKeyForItem Method 
 

Extracts the key from the specified element.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetKeyForItem(
	<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a> item
)
```

**VB**<br />
``` VB
Protected Overrides Function GetKeyForItem ( 
	item As <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetKeyForItem(
	<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>^ item
) override
```

**F#**<br />
``` F#
abstract GetKeyForItem : 
        item : <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
override GetKeyForItem : 
        item : <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
```

**JavaScript**<br />
``` JavaScript
function GetKeyForItem(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">System.Web.Hosting.VirtualFileBase</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a> element from which to extract the key (<a href="http://msdn2.microsoft.com/en-us/library/c997a0bw" target="_blank">VirtualPath</a>).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />\[Missing <returns> documentation for "M:GSF.Web.Hosting.VirtualFileBaseCollection.GetKeyForItem(System.Web.Hosting.VirtualFileBase)"\]

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_VirtualFileBaseCollection">VirtualFileBaseCollection Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_VirtualFileBaseCollection">GSF.Web.Hosting.VirtualFileBaseCollection</a><br />
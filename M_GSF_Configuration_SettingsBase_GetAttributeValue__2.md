# SettingsBase.GetAttributeValue(*TAttribute*, *TValue*) Method 
 

Attempts to find specified attribute and return specified value.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)]
protected TValue GetAttributeValue<TAttribute, TValue>(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name,
	TValue defaultValue,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TAttribute, TValue> attributeValue
)
where TAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>
Protected Function GetAttributeValue(Of TAttribute As <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>, TValue) ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	defaultValue As TValue,
	attributeValue As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of TAttribute, TValue)
) As TValue
```

**C++**<br />
``` C++
protected:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Advanced)]
generic<typename TAttribute, typename TValue>
where TAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
TValue GetAttributeValue(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, 
	TValue defaultValue, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TAttribute, TValue>^ attributeValue
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>]
member GetAttributeValue : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        defaultValue : 'TValue * 
        attributeValue : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'TAttribute, 'TValue> -> 'TValue  when 'TAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of field or property to search for attribute.</dd><dt>defaultValue</dt><dd>Type: *TValue*<br />Default value to return if attribute doesn't exist.</dd><dt>attributeValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TAttribute*, *TValue*)<br />Function delegate used to return desired attribute property.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TAttribute</dt><dd>Type of <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> to find.</dd><dt>TValue</dt><dd>Type of value attribute delegate returns.</dd></dl>

#### Return Value
Type: *TValue*<br />Specified attribute value if it exists; otherwise default value.

## See Also


#### Reference
<a href="T_GSF_Configuration_SettingsBase">SettingsBase Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />
# CollectionExtensions.GetOrDefault(*TKey*, *TValue*) Method (IDictionary(*TKey*, *TValue*), *TKey*, Func(*TKey*, *TValue*))
 

Attempts to get the value for the given key and returns the default value instead if the key does not exist in the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static TValue GetOrDefault<TKey, TValue>(
	this <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><TKey, TValue> dictionary,
	TKey key,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TKey, TValue> defaultValueFactory
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function GetOrDefault(Of TKey, TValue) ( 
	dictionary As <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(Of TKey, TValue),
	key As TKey,
	defaultValueFactory As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of TKey, TValue)
) As TValue
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename TKey, typename TValue>
static TValue GetOrDefault(
	<a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><TKey, TValue>^ dictionary, 
	TKey key, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TKey, TValue>^ defaultValueFactory
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member GetOrDefault : 
        dictionary : <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><'TKey, 'TValue> * 
        key : 'TKey * 
        defaultValueFactory : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'TKey, 'TValue> -> 'TValue 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">System.Collections.Generic.IDictionary</a>(*TKey*, *TValue*)<br />The dictionary to check for the given key.</dd><dt>key</dt><dd>Type: *TKey*<br />The key to be checked for the existence of a value.</dd><dt>defaultValueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TKey*, *TValue*)<br />The function used to generate the default value if no value exists for the given key.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>The type of the keys in the dictionary.</dd><dt>TValue</dt><dd>The type of the values in the dictionary.</dd></dl>

#### Return Value
Type: *TValue*<br />The value of the key in the dictionary or the default value if no such value exists.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(*TKey*, *TValue*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_GSF_Collections_CollectionExtensions_GetOrDefault">GetOrDefault Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />
# CollectionExtensions.AddOrUpdate(*TKey*, *TValue*) Method (IDictionary(*TKey*, *TValue*), *TKey*, Func(*TKey*, *TValue*), Func(*TKey*, *TValue*, *TValue*))
 

Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist, or updates a key/value pair in the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key already exists.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static TValue AddOrUpdate<TKey, TValue>(
	this <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><TKey, TValue> dictionary,
	TKey key,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TKey, TValue> addValueFactory,
	<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><TKey, TValue, TValue> updateValueFactory
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function AddOrUpdate(Of TKey, TValue) ( 
	dictionary As <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(Of TKey, TValue),
	key As TKey,
	addValueFactory As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of TKey, TValue),
	updateValueFactory As <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(Of TKey, TValue, TValue)
) As TValue
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename TKey, typename TValue>
static TValue AddOrUpdate(
	<a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><TKey, TValue>^ dictionary, 
	TKey key, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><TKey, TValue>^ addValueFactory, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><TKey, TValue, TValue>^ updateValueFactory
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member AddOrUpdate : 
        dictionary : <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><'TKey, 'TValue> * 
        key : 'TKey * 
        addValueFactory : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'TKey, 'TValue> * 
        updateValueFactory : <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><'TKey, 'TValue, 'TValue> -> 'TValue 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>dictionary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">System.Collections.Generic.IDictionary</a>(*TKey*, *TValue*)<br />The dictionary to add the key/value pair to if the key does not already exist.</dd><dt>key</dt><dd>Type: *TKey*<br />The key to be added or whose value should be updated</dd><dt>addValueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TKey*, *TValue*)<br />The function used to generate a value for an absent key</dd><dt>updateValueFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(*TKey*, *TValue*, *TValue*)<br />The function used to generate a new value for an existing key based on the key's existing value</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>\[Missing <typeparam name="TKey"/> documentation for "M:GSF.Collections.CollectionExtensions.AddOrUpdate``2(System.Collections.Generic.IDictionary{``0,``1},``0,System.Func{``0,``1},System.Func{``0,``1,``1})"\]</dd><dt>TValue</dt><dd>\[Missing <typeparam name="TValue"/> documentation for "M:GSF.Collections.CollectionExtensions.AddOrUpdate``2(System.Collections.Generic.IDictionary{``0,``1},``0,System.Func{``0,``1},System.Func{``0,``1,``1})"\]</dd></dl>

#### Return Value
Type: *TValue*<br />The new value for the key. This will be either be the result of addValueFactory (if the key was absent) or the result of updateValueFactory (if the key was present).

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(*TKey*, *TValue*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_GSF_Collections_CollectionExtensions_AddOrUpdate">AddOrUpdate Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />
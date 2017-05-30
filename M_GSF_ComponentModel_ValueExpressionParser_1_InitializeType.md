# ValueExpressionParser(*T*).InitializeType Method 
 

Validates that any static type *T* functionality is initialized.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> InitializeType()
```

**VB**<br />
``` VB
Public Shared Function InitializeType As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> InitializeType()
```

**F#**<br />
``` F#
static member InitializeType : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.ComponentModel.ValueExpressionParser.InitializeType = function();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if type *T* supports a parameterless constructor and was successfully initialized; otherwise, `false`.

## Remarks
As long as type *T* defines a parameterless constructor, this method will create an instance of the modeled class so that any defined static functionality will be initialized. Calling this method in advance of any of the static create or update delegate generation functions will allow modeled types to self-register any custom symbols and types that may be used during evaluation of value expressions attributes, e.g.: 
```
static MyModel()
{
    TableOperations<MyModel>.TypeRegistry.RegisterType<MyType>();
}
```


## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionParser_1">ValueExpressionParser(T) Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />
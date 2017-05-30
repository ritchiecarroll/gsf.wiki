# PropertyGridExtensions.AdjustLabelRatio Method 
 

Adjusts a property grid's label ratio

**Namespace:**&nbsp;<a href="N_GSF_Windows_Forms">GSF.Windows.Forms</a><br />**Assembly:**&nbsp;GSF.Windows (in GSF.Windows.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void AdjustLabelRatio(
	this <a href="http://msdn2.microsoft.com/en-us/library/x495ht92" target="_blank">PropertyGrid</a> grid,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ratio
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub AdjustLabelRatio ( 
	grid As <a href="http://msdn2.microsoft.com/en-us/library/x495ht92" target="_blank">PropertyGrid</a>,
	ratio As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void AdjustLabelRatio(
	<a href="http://msdn2.microsoft.com/en-us/library/x495ht92" target="_blank">PropertyGrid</a>^ grid, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ratio
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member AdjustLabelRatio : 
        grid : <a href="http://msdn2.microsoft.com/en-us/library/x495ht92" target="_blank">PropertyGrid</a> * 
        ratio : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Windows.Forms.PropertyGridExtensions.AdjustLabelRatio = function(grid, ratio);
```


#### Parameters
&nbsp;<dl><dt>grid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/x495ht92" target="_blank">System.Windows.Forms.PropertyGrid</a><br />Property grid to adjust</dd><dt>ratio</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Ratio to use use for label column</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/x495ht92" target="_blank">PropertyGrid</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks

Smaller ratios (e.g., 1.75) produce a wider label column.

This function only has an effect on property grids when their Visible property is set to True. To use this on an initially hidden property grid - set the property grid's Visible property to True at design time, call this function during form load, then set the Visible property to False.

This function was written to work with the .NET 2.0 PropertyGrid control. Note that reflection is used to set private properties of the property grid and as a result this function may not work with future versions of the .NET property grid.


## See Also


#### Reference
<a href="T_GSF_Windows_Forms_PropertyGridExtensions">PropertyGridExtensions Class</a><br /><a href="N_GSF_Windows_Forms">GSF.Windows.Forms Namespace</a><br />
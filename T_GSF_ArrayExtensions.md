# ArrayExtensions Class
 

Defines extension functions related to <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> manipulation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.ArrayExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class ArrayExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class ArrayExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class ArrayExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type ArrayExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.ArrayExtensions = function();

Type.createClass(
	'GSF.ArrayExtensions');
```

The ArrayExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_BlockCopy__1">BlockCopy(T)</a></td><td>
Returns a copy of the specified portion of the *array* array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_Combine_3">Combine(Byte[][])</a></td><td>
Combines an array of buffers together as a single image.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_Combine">Combine(Byte[], Byte[], Byte[])</a></td><td>
Combines buffers together as a single image.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_Combine_1">Combine(Byte[], Byte[], Byte[], Byte[])</a></td><td>
Combines buffers together as a single image.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_Combine_2">Combine(Byte[], Byte[], Byte[], Byte[], Byte[])</a></td><td>
Combines buffers together as a single image.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_Combine__1_5">Combine(T)(T[][])</a></td><td>
Combines array of arrays together into a single array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_Combine__1_1">Combine(T)(T[], T[])</a></td><td>
Combines arrays together into a single array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_Combine__1_2">Combine(T)(T[], T[], T[])</a></td><td>
Combines arrays together into a single array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_Combine__1_3">Combine(T)(T[], T[], T[], T[])</a></td><td>
Combines arrays together into a single array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_Combine__1_4">Combine(T)(T[], T[], T[], T[], T[])</a></td><td>
Combines arrays together into a single array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_Combine__1">Combine(T)(T[], Int32, Int32, T[], Int32, Int32)</a></td><td>
Combines specified portions of arrays together into a single array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_CompareTo__1_1">CompareTo(T)(T[], T[])</a></td><td>
Returns comparison results of two binary arrays.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_CompareTo__1">CompareTo(T)(T[], Int32, T[], Int32, Int32)</a></td><td>
Returns comparison results of two binary arrays.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_IndexOfSequence__1">IndexOfSequence(T)(T[], T[])</a></td><td>
Searches for the specified *sequenceToFind* and returns the index of the first occurrence within the *array*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_IndexOfSequence__1_1">IndexOfSequence(T)(T[], T[], Int32)</a></td><td>
Searches for the specified *sequenceToFind* and returns the index of the first occurrence within the range of elements in the *array* that starts at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_IndexOfSequence__1_2">IndexOfSequence(T)(T[], T[], Int32, Int32)</a></td><td>
Searches for the specified *sequenceToFind* and returns the index of the first occurrence within the range of elements in the *array* that starts at the specified index and contains the specified number of elements.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_ReadStructure__1">ReadStructure(T)(Byte[])</a></td><td>
Reads a structure from a byte array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_ReadStructure__1_1">ReadStructure(T)(BinaryReader)</a></td><td>
Reads a structure from a <a href="http://msdn2.microsoft.com/en-us/library/a4b8basy" target="_blank">BinaryReader</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ArrayExtensions_ValidateParameters__1">ValidateParameters(T)</a></td><td>
Validates that the specified *startIndex* and *length* are valid within the given *array*.</td></tr></table>&nbsp;
<a href="#arrayextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />
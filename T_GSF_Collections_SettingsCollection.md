# SettingsCollection Class
 

A collection of settings that can be represented as a string of key-value pairs for easy persistence and also provide built-in validation support for the settings.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">System.Collections.Generic.Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Collections.SettingsCollection<br />
**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public class SettingsCollection : <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public Class SettingsCollection
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public ref class SettingsCollection : public <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type SettingsCollection =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.SettingsCollection = function();

Type.createClass(
	'GSF.Collections.SettingsCollection',
	<a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary`2</a>);
```

The SettingsCollection type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_SettingsCollection__ctor">SettingsCollection()</a></td><td>
Initializes a new instance of the SettingsCollection class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_SettingsCollection__ctor_1">SettingsCollection(IDictionary(String, String))</a></td><td>
Initializes a new instance of the SettingsCollection class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_SettingsCollection__ctor_3">SettingsCollection(IEqualityComparer(String))</a></td><td>
Initializes a new instance of the SettingsCollection class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_SettingsCollection__ctor_2">SettingsCollection(IDictionary(String, String), IEqualityComparer(String))</a></td><td>
Initializes a new instance of the SettingsCollection class.</td></tr></table>&nbsp;
<a href="#settingscollection-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132092" target="_blank">Comparer</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> that is used to determine equality of keys for the dictionary.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zhcy256f" target="_blank">Count</a></td><td>
Gets the number of key/value pairs contained in the <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9tee9ht2" target="_blank">Item</a></td><td>
Gets or sets the value associated with the specified key.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/yt2fy5zk" target="_blank">Keys</a></td><td>
Gets a collection containing the keys in the <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_SettingsCollection_Validation">Validation</a></td><td>
Gets the <a href="T_GSF_Validation_ValidationService">ValidationService</a> object used to perform validation on the <a href="http://msdn2.microsoft.com/en-us/library/ekcfxy3x" target="_blank">Values</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ekcfxy3x" target="_blank">Values</a></td><td>
Gets a collection containing the values in the <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr></table>&nbsp;
<a href="#settingscollection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k7z0zy8k" target="_blank">Add</a></td><td>
Adds the specified key and value to the dictionary.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/b5txwy7s" target="_blank">Clear</a></td><td>
Removes all keys and values from the <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/kw5aaea4" target="_blank">ContainsKey</a></td><td>
Determines whether the <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> contains the specified key.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/a63811ah" target="_blank">ContainsValue</a></td><td>
Determines whether the <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> contains a specific value.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9c6ftx8b" target="_blank">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/yy8be3bb" target="_blank">GetObjectData</a></td><td>
Implements the <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a> interface and returns the data needed to serialize the <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/t71h85y4" target="_blank">OnDeserialization</a></td><td>
Implements the <a href="http://msdn2.microsoft.com/en-us/library/wf4375ks" target="_blank">ISerializable</a> interface and raises the deserialization event when the deserialization is complete.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/kabs04ac" target="_blank">Remove</a></td><td>
Removes the value with the specified key from the <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_SettingsCollection_ToString">ToString</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> representation of SettingsCollection.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_SettingsCollection_TryAdd">TryAdd</a></td><td>
Adds an element with the specified *key* and *value* if an element is not present with the specified *key*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bb347013" target="_blank">TryGetValue</a></td><td>
Gets the value associated with the specified key.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>).)</td></tr></table>&nbsp;
<a href="#settingscollection-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_SettingsCollection_op_Implicit_1">Implicit(String to SettingsCollection)</a></td><td>
Implicitly converts <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> to SettingsCollection.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_SettingsCollection_op_Implicit">Implicit(SettingsCollection to String)</a></td><td>
Implicitly converts SettingsCollection to a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.</td></tr></table>&nbsp;
<a href="#settingscollection-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#settingscollection-class">Back to Top</a>

## Examples
This example shows how to use SettingsCollection for key-value pair type settings and apply validation to them: 
```
using System;
using System.Collections.Generic;
using GSF.Collections;
using GSF.Validation;

class Program
{
    static void Main(string[] args)
    {
        // Initialize settings.
        SettingsCollection settings = "Server=localhost;Port=5000";
        // Add validation rules.
        settings.Validation.AddValidation("Server", new NonNullStringValidator());
        settings.Validation.AddValidation("Port", new NonNullStringValidator());
        settings.Validation.AddValidation("Port", new NumericRangeValidator(1000, 2000));

        // Validate settings.
        string errors;
        if (!settings.Validation.Validate(out errors))
        {
            // Show validation errors.
            Console.WriteLine(string.Format("Settings: {0}\r\n", settings));
            Console.WriteLine(errors);
        }
        else
        {
            // Show stored settings.
            foreach (KeyValuePair<string, string> setting in settings)
            {
                Console.WriteLine(string.Format("Key={0}; Value={1}", setting.Key, setting.Value));
            }
        }

        Console.ReadLine();
    }
}
```


## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br /><a href="T_GSF_Validation_ValidationService">GSF.Validation.ValidationService</a><br />
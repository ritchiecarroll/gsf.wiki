# ValidationService Class
 

A class that facilitates value validation using <a href="T_GSF_Validation_IValidator">IValidator</a> implementations.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Validation.ValidationService<br />
**Namespace:**&nbsp;<a href="N_GSF_Validation">GSF.Validation</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ValidationService
```

**VB**<br />
``` VB
Public Class ValidationService
```

**C++**<br />
``` C++
public ref class ValidationService
```

**F#**<br />
``` F#
type ValidationService =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Validation.ValidationService = function();

Type.createClass(
	'GSF.Validation.ValidationService');
```

The ValidationService type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Validation_ValidationService__ctor">ValidationService</a></td><td>
Initializes a new instance of the ValidationService class.</td></tr></table>&nbsp;
<a href="#validationservice-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Validation_ValidationService_AddValidation">AddValidation</a></td><td>
Adds a new validation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Validation_ValidationService_Validate">Validate</a></td><td>
Executes all validations.</td></tr></table>&nbsp;
<a href="#validationservice-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#validationservice-class">Back to Top</a>

## Examples
This example shows how to use ValidationService for input validation: 
```
using System;
using System.Collections.Generic;
using GSF.Validation;

class Program
{
    static void Main(string[] args)
    {
        // Dictionary where captured user input is saved.
        Dictionary<string, string> input = new Dictionary<string, string>();

        // Validation service that will validate user input.
        ValidationService validation = new ValidationService(delegate(string source)
            {
                string value;
                if (input.TryGetValue(source, out value))
                    return input[source];
                else
                    return string.Empty;
            });

        // Add validation rules to the validation service.
        validation.AddValidation("Name", new NonNullStringValidator());
        validation.AddValidation("Email", new EmailAddressValidator());

        // Capture user input.
        Console.Write("Enter name: ");
        input["Name"] = Console.ReadLine();
        Console.Write("Enter email: ");
        input["Email"] = Console.ReadLine();
        Console.WriteLine("");

        // Validate user input.
        string errors;
        if (!validation.Validate(out errors))
            Console.WriteLine(errors);
        else
            Console.WriteLine("No validation errors were found!");

        Console.ReadLine();
    }
}
```


## See Also


#### Reference
<a href="N_GSF_Validation">GSF.Validation Namespace</a><br /><a href="T_GSF_Validation_IValidator">GSF.Validation.IValidator</a><br />
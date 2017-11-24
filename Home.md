Welcome to the LudumDare40 wiki!

Still in progress.

## Code style

* Type and namespaces: UpperCamelCase
* Interfaces: UpperCamelCase
* Type parameters: UpperCamelCase
* Methods, properties and events: UpperCamelCase
* Local variables, constants, statics (public and private): lowerCamelCase
* Parameters: lowerCamelCase
* Enum members: UpperCamelCase
* Local functions: UpperCamelCase

**Example:**

`namespace ExampleNamespace`   
`{`   
   `public string exampleName;`   
   `private int exampleVariable;`   
   `static bool exampleStatic = true;`   
   `public static void Main()`   
   `{`   
       `ExampleFunction();`   
   `}`   

   `private void ExampleFunction(int parameterExample, string textParameter)`   
   `{`   
      `print(textParameter + parameterExample.ToString());`   
   `}`   
`}`   

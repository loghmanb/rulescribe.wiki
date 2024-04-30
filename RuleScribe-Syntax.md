### RuleScribe Syntax

#### Conditional Statements:

```plaintext
If condition Then
    // Write what you want if the condition is true
Else
    // Write what you want if the condition is false
End
```

The `Else` section is optional.

#### Loops:

**For Loop:**

```plaintext
For var FROM start To end Step step Do
    // Code for loop comes here
End
```

**While Loop:**

```plaintext
While condition Do
    // Code for loop
End
```

#### Rule Definition:

```plaintext
Rule "rule name or short description"
When condition
Then
    // Your code comes here
End
```

#### Function Definition:

```plaintext
Function fun name (param1, param2,...) Do
    // Function body
End
```

#### Method Invocation:

```plaintext
Call an object method myMethod of myObj: myMethod@myObj(parameters come here)
```

#### Accessing Object Fields:

```plaintext
Get an object field myField from myObject: myObject.myField
```

#### Calling Built-in Functions:

```plaintext
Call a built-in function: myFunc(params,...)
```

This syntax allows you to express complex business logic in a clear and intuitive manner, making it easier to define rules, loops, functions, and method invocations within your RuleScribe scripts.
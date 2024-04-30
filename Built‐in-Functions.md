The `EngineScope` class in RuleScribe is essential for managing variables and functions within the RuleScribe engine. Let's break down its usage:

### EngineScope

The `EngineScope` keeps track of all variables and functions accessible within the RuleScribe engine.

#### `builtinFunction`

The `builtinFunction` property is used to store application functions that can be invoked within RuleScribe rules. Here's how you can define and add functions to the `builtinFunction`:

```typescript
const scope = new EngineScope();
scope.builtinFunction.set("print", {
    func: console.log
});
```

In this example, we're adding the `console.log` function to the scope, allowing it to be called from within RuleScribe rules.

#### Example Rule

After adding functions to the scope, you can use them within RuleScribe rules. For example:
```plaintext
Rule "Hello World!"
When True Then
    print("Hello World!")
End
```

#### Setting Instance Methods

If you want to set a specific instance method from a class, you need to specify the `thisArg` parameter to ensure that the method is executed in the correct context. Here's how you can set an instance method:

```typescript
class Application {
    constructor(public readonly fullName: string) {}

    accept() {
        console.log(`${this.fullName}'s application has been accepted`);
    }
    // Other methods...
}

const application = new Application('Foo Bar');
const scope = new EngineScope();
scope.builtinFunction.set("accept", {
    func: application.accept,
    thisArgs: application
});
```

Now, the `accept` method of the `Application` instance `application` is added to the scope with the correct context.

#### Example Rule

After adding functions to the scope, you can use them within RuleScribe rules. For example:

```plaintext
Rule "Accept Application"
When True Then
    accept()
End
```

In this rule, the `accept` method, defined earlier and added to the scope, is called when the condition is met.

By leveraging the `EngineScope`, you can manage and access variables and functions effectively within the RuleScribe engine, enabling powerful rule-based logic in your applications.
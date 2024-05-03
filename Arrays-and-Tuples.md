# Arrays 

* `const names: string[] = [];`
* `names.push("Dylan"); // no error`
* `// names.push(3); // Error: Argument of type 'number' is not assignable to parameter of type 'string'.`

* The `readonly ` keyword can prevent arrays from being changed.
* `const names: readonly string[] = ["Dylan"];`
* `names.push("Jack"); // Error: Property 'push' does not exist on type 'readonly string[]'.`
* `// try removing the readonly modifier and see if it works?`

# Typed Arrays

* `// define our tuple`
* `let ourTuple: [number, boolean, string];`

* `// initialize correctly`
* `ourTuple = [5, false, 'Coding God was here'];`

# Readonly Tuple
* `// define our readonly tuple`
* `const ourReadonlyTuple: readonly [number, boolean, string] = [5, true, 'The Real Coding God'];`
* `// throws error as it is readonly.`
* `ourReadonlyTuple.push('Coding God took a day off');`

# Named Tuples
Named tuples allow us to provide context for our values at each index.
* `const graph: [x: number, y: number] = [55.2, 41.3];`

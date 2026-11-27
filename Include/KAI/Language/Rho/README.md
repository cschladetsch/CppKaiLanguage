# Rho Language

Rho is an infix-notation language in the KAI system, designed to provide a familiar programming experience similar to Python, Ruby, or JavaScript. Rho compiles down to Pi operations, combining the expressiveness of modern syntax with the power of KAI's stack-based execution model.

## Overview

Rho serves as KAI's high-level programming language, offering conventional syntax while maintaining full access to Pi's capabilities and KAI's distributed object model. It's ideal for application logic, scripting, and rapid prototyping.

### Key Features

- **Infix notation**: Conventional syntax with operators between operands
- **Python-like syntax**: Familiar control structures and expressions
- **Pi integration**: Seamless embedding of Pi code within Rho expressions
- **First-class continuations**: Native support for advanced control flow
- **Strong typing**: Type safety across operations and network boundaries
- **Network transparency**: Distributed execution support

## Language Architecture

**[Complete Rho Architecture Diagrams](../../../../resources/diagrams/rho-language-architecture.md)** - Detailed visual documentation of Rho's infix language translation pipeline, expression handling, and Pi integration mechanisms.

### Rho Infix Language Translation Pipeline

```mermaid
graph TB
    subgraph "Rho Source Code"
        SRC["Rho Source<br/>fun add(a, b)<br/>result = add(5, 3)"]
    end
    
    subgraph "Lexical Analysis"
        LEX["Rho Lexer<br/>Tokenization"]
        TOKENS["Token Stream<br/>FUN, IDENTIFIER, LPAREN<br/>IDENTIFIER, COMMA"]
    end
    
    subgraph "Syntax Analysis"  
        PAR["Rho Parser<br/>AST Construction"]
        AST["Rho AST Nodes<br/>Function nodes<br/>Expression nodes<br/>Statement nodes"]
    end
    
    subgraph "Translation to Pi"
        TRANS["Rho Translator<br/>AST → Pi Operations"]
        PI_OPS["Pi Operation Stream<br/>Stack-based operations"]
    end
    
    subgraph "Execution Environment"
        EXE["Executor<br/>Stack-based VM"]
        DS["Data Stack<br/>Values & Objects"]
        CS["Context Stack<br/>Functions & Scope"]
        REG["Registry<br/>Variables & Functions"]
    end
    
    SRC --> LEX
    LEX --> TOKENS
    TOKENS --> PAR
    PAR --> AST
    AST --> TRANS
    TRANS --> PI_OPS
    PI_OPS --> EXE
    EXE <--> DS
    EXE <--> CS
    EXE <--> REG
    
    style SRC fill:#e8f5e8
    style TRANS fill:#ff9800
    style PI_OPS fill:#9c27b0
    style EXE fill:#4caf50
```

### Core Components

- **Rho.h**: Main language interface and utilities
- **RhoLexer.h**: Tokenizes Rho source code into tokens
- **RhoParser.h**: Builds abstract syntax trees from token streams
- **RhoTranslator.h**: Converts AST to Pi operations for execution
- **RhoAstNode.h**: AST node definitions for Rho language constructs
- **RhoToken.h**: Token type definitions and utilities
- **RhoLang.h**: Language-specific constants and configuration

### Translation Pipeline

Rho → Lexer → Parser → AST → Translator → Pi Operations → Executor

## Basic Syntax

### Variables and Assignment
```rho
x = 42
name = "Alice"
is_valid = true

// Multiple assignments
a = b = c = 0

// Compound assignments: count op= e is count = count op e
count += 5
count -= 3
count *= 2
count /= 4
count %= 3
xs[0] += 1        // on elements too
name += "!"       // and strings

// && and || stop as soon as the result is known
ok = xs.size() > 0 && xs[0] == 1    // no index if xs is empty

// Strings take escapes: \n \t \r \0 \\ \" \'
s = "line one\nline two"
t = 'it\'s'
```

### Control Structures
```rho
// Conditionals
if x > 10
    print("Greater than 10")
else
    print("10 or less")

// Loops
while count < 10
    count = count + 1

for i = 0; i < 10; i = i + 1
    sum = sum + i
```

### Functions
```rho
fun add(a, b)
    return a + b

result = add(5, 3)  // 8
```

A function is bound when its `fun` statement runs, so define it before the
first call. (Sigma hoists its top-level functions when it writes Rho, so in
Sigma the order does not matter.)

### Lists

```rho
xs = [10, 20, 30]
xs[1]            // 20
xs.at(1)         // 20, the same as xs[1]
xs[1] = 25
xs.push(40)
xs.size()        // 4
xs.slice(1, 3)   // [25, 30]

[10, 20].at(0)   // 10: a literal takes methods

s = "hello"
s[1]             // "e"
s.at(4)          // "o"
"hello".at(0)    // "h"
"hello".size()   // 5
```

`[ ]` must follow a name or a call, not a list or string literal:
`[10, 20][0]` reads as two lists, so it is an error that suggests `.at(i)`,
and `"ab"[0]` is rejected the same way. `.at` also works on maps, and raises
the same errors as `[ ]`.

### Errors

Lexer and parser errors give a 1-based `line:column`, the source line and a
caret:

```
2:5: Unterminated string literal

x = 1
y = "abc
    ^
```

Runtime errors give the position of the instruction that failed in the same
way, inside function bodies and blocks too. Using a name that was never
assigned, or calling a function that was never defined, throws
`CannotResolve`:

```
1:7: CannotResolve: label=undefinedvar

print(undefinedvar)
      ^
```

An index outside `0 .. size - 1`, on a list or a string, is a runtime error
at the `[` for reads and writes alike, as is a missing map key, a non-integer
list index, or indexing a value that is not a list, map or string:

```
2:9: Index out of range: index=5, size=2

print(xs[5])
        ^
```

Negative indexes do not count from the end.

Code inside a `pi { }` block is recorded at its Pi tokens, so a runtime error
there points into the Rho line:

```
2:21: Assertion failed

y = pi { 1 1 + 3 == assert }
                    ^
```

Text is translated as statements (`Structure::Statement` or
`Structure::Program`), so every line runs. Translating with
`Structure::Expression` accepts exactly one expression: anything after it
other than newlines and semicolons is an `Unexpected input after expression`
error.

## Documentation and Examples

### Comprehensive Tutorial
- **[Rho Tutorial](../../../../Doc/RhoTutorial.md)** - Complete Rho language guide with examples

### Test Suite and Examples  
- **[Rho Tests](../../../../Test/Language/TestRho/)** - Extensive test suite with 100+ test files
- **[Rho Scripts](../../../../Test/Language/TestRho/Scripts/)** - Example Rho programs including:
  - Basic operations and arithmetic
  - Control flow and loops
  - Function definitions and calls
  - Object-oriented patterns
  - Pi integration examples
  - Advanced language features

### Key Example Scripts
- **[BasicTest.rho](../../../../Test/Language/TestRho/Scripts/BasicTest.rho)** - Fundamental Rho operations
- **[Function.rho](../../../../Test/Language/TestRho/Scripts/Function.rho)** - Function definition examples
- **[Conditional.rho](../../../../Test/Language/TestRho/Scripts/Conditional.rho)** - Control flow patterns
- **[TutorialExample.rho](../../../../Test/Language/TestRho/Scripts/TutorialExample.rho)** - Tutorial code samples
- **[PiBlockTest.rho](../../../../Test/Language/TestRho/Scripts/PiBlockTest.rho)** - Pi integration examples

## Pi Integration

### Rho-Pi Integration Architecture

```mermaid
graph TB
    subgraph "Rho Code with Pi Blocks"
        RHO_CODE["Rho Code<br/>result = 5 + pi( operations )"]
        PI_INLINE["Inline Pi: pi( 2 3 + )"]
        PI_BLOCK["Pi Block:<br/>pi( operations )"]
    end
    
    subgraph "Translation Process"
        RHO_PARSE["Parse Rho Expression"]
        PI_PARSE["Parse Embedded Pi"]
        COMBINE["Combine Operations"]
    end
    
    subgraph "Execution"
        RHO_EXEC["Execute: 5 push"]
        PI_EXEC["Execute: 2 3 +"]
        FINAL_EXEC["Execute: +"]
        RESULT["Result: 10"]
    end
    
    subgraph "Variable Sharing"
        RHO_VAR["Rho Variables<br/>Accessible via @"]
        PI_VAR["Pi Variables<br/>Stored with #"]
        SHARED_REG["Shared Registry<br/>Cross-language access"]
    end
    
    RHO_CODE --> RHO_PARSE
    PI_INLINE --> PI_PARSE
    PI_BLOCK --> PI_PARSE
    
    RHO_PARSE --> COMBINE
    PI_PARSE --> COMBINE
    COMBINE --> RHO_EXEC
    RHO_EXEC --> PI_EXEC
    PI_EXEC --> FINAL_EXEC
    FINAL_EXEC --> RESULT
    
    RHO_VAR <--> SHARED_REG <--> PI_VAR
    
    style PI_INLINE fill:#9c27b0
    style PI_BLOCK fill:#9c27b0
    style SHARED_REG fill:#ff9800
```

One of Rho's most powerful features is seamless Pi integration:

```rho
// Inline Pi expressions
result = 5 + pi{ 2 3 + }  // result = 10

// Pi code blocks
pi{
    1 2 3 + +    // Calculate 1 + 2 + 3
    'sum #       // Store in variable 'sum'
}

// Access Pi variables
total = sum @    // Retrieve Pi variable value
```

## Integration with KAI

### Console Support
```bash
# Start in Rho mode
$ ./Console -l rho
Rho λ x = 5 + 3
[0]: 8

# Switch languages in console
Pi λ rho
Rho λ 
```

### Network Programming
```rho
// Network node creation and communication
node = Network.CreateNode()
node.Connect("192.168.1.100", 8080)

// Distributed computation
result = node.RemoteExecute("calculateSum", [1, 2, 3, 4, 5])
```

### KAI Object System
```rho
// Access KAI registry
registry = System.Registry

// Create KAI objects
vector = registry.New("Vector3", 1.0, 2.0, 3.0)
normalized = vector.Normalize()
```

## Advanced Features

### Anonymous Functions and Closures
```rho
// Anonymous functions
square = fun(x) { return x * x }

// Function as arguments
numbers = [1, 2, 3, 4, 5]
squared = map(numbers, fun(x) { return x * 2 })
```

### Continuations
```rho
// Creating continuations
cont = {
    x = 10
    y = 20
    x + y
}

result = cont()  // 30
```

### Object-Oriented Patterns
```rho
// Constructor pattern
fun createPerson(name, age) {
    return {
        "name": name,
        "age": age,
        "greet": fun() { 
            return "Hello, " + name 
        }
    }
}

person = createPerson("Alice", 30)
greeting = person["greet"]()
```

## Development Workflow

### Running Rho Code
```bash
# Interactive mode
./Console -l rho
Rho λ x = 5 * 3

# Script execution
./Console script.rho

# With debugging
./Console -t 2 script.rho
```

### Testing Rho Code
```bash
# Run Rho-specific tests
./run_all_tests.sh rho

# Or specific test categories
ctest -R TestRho

# Run specific test script
./Console Test/Language/TestRho/Scripts/BasicTest.rho
```

## Language Status

### Fully Implemented Features
- **Basic syntax**: Variables, operators, expressions
- **Control flow**: if/else, while, for, do-while loops
- **Functions**: Definition, calls, parameters, return values
- **Pi integration**: Inline Pi blocks and variable access
- **Arrays**: Creation, indexing, basic operations
- **Comments**: Single-line and block comments

### Advanced Features
- **Continuations**: First-class continuation support
- **Scoping**: Lexical scoping with proper variable resolution
- **Type system**: Dynamic typing with type checking
- **Error handling**: Exception propagation and handling
- **Network integration**: Distributed execution capabilities

### Test Coverage
- **200+ test cases** covering all language features
- **Comprehensive script library** with real-world examples
- **Continuous integration** ensuring language stability
- **Performance benchmarks** validating execution efficiency

## Performance Characteristics

- **Compilation speed**: Fast translation to Pi operations
- **Runtime efficiency**: Leverages Pi's optimized stack execution
- **Memory usage**: Efficient memory management through KAI's GC
- **Network performance**: Optimized serialization for distributed execution

## Best Practices

1. **Readable code**: Use meaningful variable and function names
2. **Consistent style**: Follow consistent indentation and formatting
3. **Error handling**: Use assertions and proper error checking
4. **Modular design**: Break code into reusable functions
5. **Pi integration**: Use Pi judiciously for performance-critical sections
6. **Testing**: Write comprehensive tests for all functionality

## Common Patterns

### Error Handling
```rho
assert(x > 0, "x must be positive")

// Validation patterns
if (!isValid(input)) {
    System.Error("Invalid input: " + input)
    return false
}
```

### Iteration Patterns
```rho
// Array processing
for (i = 0; i < array.Count; i = i + 1) {
    process(array[i])
}

// Accumulation
sum = 0
for (i = 0; i < values.Count; i = i + 1) {
    sum = sum + values[i]
}
```

### Function Composition
```rho
// Higher-order functions
fun compose(f, g) {
    return fun(x) { return f(g(x)) }
}

addThenSquare = compose(square, add5)
result = addThenSquare(3)  // (3 + 5)^2 = 64
```

## See Also

- **[Language System Overview](../README.md)** - Overview of all KAI languages
- **[Pi Language](../Pi/README.md)** - Stack-based foundation language
- **[Tau Language](../Tau/README.md)** - IDL for network code generation
- **[Common Language Infrastructure](../Common/README.md)** - Shared language components

## Real-World Applications

Rho is particularly well-suited for:

1. **Application logic**: Business logic and user interfaces
2. **Scripting**: Configuration and automation scripts
3. **Rapid prototyping**: Quick implementation and testing of ideas
4. **Network programming**: Distributed system coordination
5. **System integration**: Glue code between different components
6. **Educational purposes**: Teaching programming concepts

Rho provides the perfect balance between familiarity and power, making KAI's advanced capabilities accessible to developers while maintaining the full expressiveness of the underlying system.

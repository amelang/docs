## Notation

Ame’s grammar is described using the standard ISO Extended Backus-Naur (EBNF) form.

| Construct | Example | Meaning |
| --------- | ------- | ------- |
| `=` | `underscore = "_" ;` | A rule definition
| `" " (space)` | `let identifier = expression ;` | Concatenation between two items
| `|` | `"True" | "False"` | Alternate choice
| `;` | `space = " " ;` | A termination
| `[]` | `[ parameter_list ]` | An optional item
| `{}` | `{ item }` | Zero or more repetitions
| `,{}` | `expr { "," expr }` | One or more repetitions
| `()` | `("e" | "E")` | Groups items together
| `"..."` | `"a"` | A termination literal
| `a-b` | `unicode_scalar - ( "'" | "\" | "\n" | "\r"  | "u")` | An exception that matches a excluding strings that match b
| `a...b` | `"a" ... "z"` | A special sequence from a to b

## Lexical Structure

### Source Encoding

An Ame program consists of one or more modules. Every source file defines a single module, and is interpreted as a sequence of Unicode characters encoded in UTF-8. 

Comments, character and string literals may contain input outside of the ASCII subset. Syntax, keywords, operators and identifiers are formed from the ASCII subset (U+0000 - U+007F) of Unicode. The resulting sequence of characters is then converted into tokens.

### Character Set

The following rules denote individual characters and classes of characters:

```ebnf
newline = (* the code point U+000A *)
unicode_char = (* any code point except for newline *)
```

Note that unicode_char may only appear within comments and within character and string literals. In every other position the source text is restricted to the ASCII subset.

### Letters and Digits

The following rules denote the letters and digits used to form tokens in the language:

```ebnf
alpha = "a" ... "z" | "A" ... "Z" ;
digit = "0" ... "9";
alnum = digit | alpha
hex_digit = digit | "a" ... "f" | "A" ... "F" ;
binary_digit = "0" | "1" ;
octal_digit = "0" ... "7" ;
underscore = "_" ;
space = " " ;
```

### Line Terminators

A line is terminated by the ASCII Line Feed character (U+000A), the newline. The newline character is significant, as it is used to separate expressions and statements, similar to a semicolon. Like white space it separates tokens, but is significant.

### White Space

White space refers to the space character (U+0020), the horizontal tab (U+0009), and the carriage return (U+000D). White space separates tokens and is otherwise insignificant. 

### Comments

A line comment begins with two dashes (`--`) and stops at the end of the line. 

There is no notion of block comments, and Ame will not support block comments because it makes the parsing process more complicated: you must specify delimiter paring, nesting behaviour, and interaction with other tokens. This may be revisited in the future if the pros of adding block comments outweighs the cons. For now, there isn’t a strong enough reason to add them into the language.

A comment does not begin inside a character, string, or byte literal, nor inside another comment.

### Doc Comment

A doc comment is a special line comment of the form `--- text`. These comments cannot be nested. They are treated as special tokens and attached directly to AST nodes during parsing.

!!! note

    The design for doc comments has NOT been finalized and is subject to change.

### Tokens

A source file is translated into a sequence of tokens using maximal munch, by repeatedly removing the longest prefix of the remaining input that forms a valid token. Comments, white space and most line terminators (excluding the newline character) are not tokens, and discarded during scanning.

There are four classes of tokens: identifiers, keywords, punctuation and operators, and literals.

### Identifiers

An identifier starts with an alphabetic character or an underscore (`_`), followed by any number of alphanumeric characters or underscores. They are case-sensitive:

```ebnf
identifier = ( alpha | "_" ) { ( alnum | "_" ) } ;
```

### Keywords

The following are reserved keywords, and cannot be used as identifiers:

```ebnf
True     False     not     and     or
fn       let       var     const   return
if       then      else    in      do
for      while     loop    match   with
type     use       self    as 
effect   uses      resume
```

The built-in types are also reversed:

```ebnf
Bool    Byte    Char    Float    Int    String
```

### Operators and Punctuation

Listed below are the following valid operators and punctuation in Ame:

| Token(s) | Description |
| -------- | ----------- |
| `+ - * / %` | Arithmetic operators
| `|` | Vertical bar
| `|>` | Pipe operator
| `=` | Definition / binding
| `:=` | Assignment
| `+=  -= *= /= %=` | Assignment compound operators
| `== != > >= < <= == !=` | Comparision operators
| `->` | Return type
| `=>` | Match arms / lambda
| `( and )` | Function call / declarations and tuple literals
| `[ and ]` | Array literals
| `,` | Separates tuples, array and record elements
| `:` | Name binding patterns

!!! note

    As the language expands, so will the keywords, operators and punctuation.

## Literals

A literal represents a fixed value. Ame has 7 types of literals, and they are all defined in the following sections.

### Integer Literals

An integer literal represents a 64-bit integer constant, and can be written in decimal, binary, octal or hexadecimal.

```ebnf
integer_literal = decimal_integer
                | hexadecimal_integer
                | binary_integer
                | octal_integer ;

decimal_integer = digit { digit } ;
hexadecimal_integer = "0" ( "x" | "X")  hex_digit { hex_digit } ;
binary_integer = "0" ( "b" | "B" ) binary_digit { binary_digit } ;
octal_integer = "0" ( "o" | "O" ) octal_digit { octal_digit } ;
```

!!! note

    This may change if more integer types are needed in the language. For now, integers will remain 64-bit and signed.

### Floating-Point Literals

A floating-point literal represents a 64-bit real constant written in decimal form. 

```ebnf
float_literal = decimal_integer "." decimal_integer [ scientific_notation ]
              | decimal_integer scientific_notation ;
scientific_notation = ( "e" | "E" ) [ "+" | "-" ] decimal_integer ;
```

### Byte Literals

A byte literal represents an 8-bit unsigned integer. Unlike other languages where a byte literal exposes a raw ASCII byte, a byte literal represents an 8-bit unsigned integer. It is prefixed by the ‘b’ character and a single apostrophe.

```ebnf
byte_literal = “b’” decimal_integer ;
```

!!! note

    This literal may be removed in future revisions.

### Char Literals

A char literal is a 32-bit unsigned integer that stores a single character, and occupies 4 bytes of memory. A character is indicated by single quotation marks.

```ebnf
char_literal = "'" char_element "'" ;
char_element = unicode_no_quote | escape_sequence ;

unicode_scalar = "\u{0000}" ... "\u{D7FF}" | "\u{E000}" ... "\u{10FFFF}" ;
unicode_no_quote = unicode_scalar - ( "'" | “‘“ | "\" | "\n" | "\r" )  ;

escape_sequence = "\" ( simple_escape | unicode_escape ) ;

simple_escape   = "0" | "n" | "r" | "t" | "\" | "'" | '"' ;
unicode_escape  = "u{" hex_digit { hex_digit } "}" ;
```

### String Literals

A string is an immutable sequence of characters enclosed in double quotation marks.

```ebnf
string_literal = “”” { char_element } “”” ;
```

### Bool Literals

A bool is an integer type that will be either `True`or `False`, and occupies 1 byte of memory.

```ebnf
bool_literal = “True” | “False” ;
```

### The Unit Literal

The single value of the unit type, `()`. 

This value holds no meaningful data and is somewhat similar to void in imperative languages. Unlike void, unit is a first-class type that can be stored, passed as an argument, or used as a type parameter without special rules. It does not represent the absence of an expected value, but rather, the presence of a trivial, empty value.

```ebnf
unit_literal = “(“ “)” ;
```

## Variables

A variable is a named value that can be immutable or mutable. A variable declaration, regardless of its type of mutability, binds an identifier to a memory location of a specified or inferred type.

An **immutable** variable declaration may appear at the module level or within the body of a function. Such a variable declared at the module level has a “single-file scope”. 

It is global in the sense that all functions inside the module have access to the variable. However, other modules cannot access this variable unless exported publicly via the pub keyword.

A **mutable** variable declaration may only appear within the body of a function. This prevents hidden global state, and makes it easier to control side effects. 

Variables declared in a function body, regardless of their mutability, are local variables. Unlike other languages, a variable must be *explicitly initialized* with a value at declaration. 

As Ame is a functional-first language, expressions produce values. Having uninitialized variables would make no sense, as the language has no concept of “null”. 

### Immutable Variables

A let binding, otherwise known as an immutable variable, binds a name to a value. It uses the binding symbol `=`, and is declared at the module or function level. 

The type does not need to be specified, as the compiler will automatically deduce the type from the assigned value.

```ebnf
binding_decl = ("let" | “var” | “const”)  identifier [ ":" type ] "=" expr ;
```

### Mutable Variables

A mutable variable binds a name to a value, and can be reassigned. Like immutable variables, the type does not need to be specified. 

Reassigning a value is done with the assignment operator symbol `:=`. Using the binding symbol to reassign an existing mutable variable will result in a compilation error. 

Mutable variables can only be declared at the function level, making it easier to track side effects.

```ebnf
assignment_expr = expr “:=” expr ;
```

## Constants

A constant is similar to an immutable variable, but is determined at compile time. Type annotations are optional; constants are otherwise inferred. 

```ebnf
binding_decl = ("let" | “var” | “const”)  identifier [ ":" type ] "=" expr ;
```

!!! note

    A constant doesn’t require type annotations because Ame only has one integer and floating point type, 
    making type inference relatively straightforward. If more integer / floating point types are added, this will be revisited.

## Types

A type is a classification that defines a set of possible values alongside the operations applicable to those values. 

A type defines a set of possible values an expression or variable can take along with the operations applicable to those values. Types are categorized into the following categories: atomic (scalar), product, sum, collection, function, and generic types.

### Atomic Types

These types are similar to primitive types in other languages. These data types cannot be broken down into smaller component types within the language’s type system. The atomic types are: Int (64-bits), Float (64-bits), Byte (8-bits, unsigned), Char (32-bits), String, Bool, and () (Unit).

```ebnf
type = atomic_type 
     | product_type 
     | sum_type
     | collection_type
     | function_type
     | generic_type  ; 

atomic_type = "Int" | "Float" | "Byte" | "Char" | "String" | "Bool" | "()"  ;
```

### Product Types

A product type is an algebraic data type (ADT) that represents an AND relationship. In Ame, these types are represented as tuples and records.

A tuple is a fixed-size data structure that stores elements of different data types (heterogeneous) in contiguous memory locations.

A record is an algebraic data type that defines a composite type. It contains named fields only.

!!! note

    Unlike Haskell and OCaml, members are private by default, and to make them public and available to other modules, the pub keyword should be used.

```ebnf
product_type = tuple_type | record_type ;
tuple_type = 
record_type =
```

!!! note

    TODO: Implement the grammar notation.

### Sum Types

A sum type is an algebraic data type that represents an OR relationship. In Ame, this type is represented as a variant. 

A variant is a sum type that can store data through the use of constructors. If a variant has no constructor, it stores no data. If it does, then it stores the data that is defined by the constructor.

```ebnf
sum_type = 
```

!!! note

    TODO: Implement the grammar notation.

### Collection Types

#### Array Types

An array type is a dynamic data structure that stores elements of the same data type (homogenous) in contiguous memory locations. 

An array in Ame doesn’t have a fixed size, but you can reserve an amount of space using the `reserve()` function.

!!! note

    TODO: Implement the grammar notation.

```ebnf
```

#### Map Types

A map type is a generic associative container that stores key-value pairs, where each key of type K is uniquely associated with a value of type V. It provides efficient lookup, insertion, and removal operations based on keys.

```ebnf
```

!!! note

    TODO: Implement the grammar notation.

### Function Types

Functions are first-class values in Ame. They can be passed as an argument, returned from a function, and stored in data structures.

```ebnf
function_type = 
```

!!! note

    TODO: Implement the grammar notation.

### Generic Types

??? info "This section will be implemented later." 

    The syntax for generics are still being explored. 
    I'm leaning towards Gleam’s `()` syntax as opposed to the <> syntax. 
    The only issue with the former is that groupings are represented using `()` already.

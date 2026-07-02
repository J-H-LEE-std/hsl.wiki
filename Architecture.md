# HS-L Architecture (Interpreter & Language Specification)

> This document describes the **interpreter architecture** and **language specification** of HS-L from a developer's perspective. It is based on the implementation of lexer, parser, AST, evaluator, runner, and logging modules.

---

## 1. Interpreter Overview

Processing pipeline:

![flowchart-architecture](https://github.com/user-attachments/assets/28e630cf-af46-46bd-b13c-f1f38dc21f5a)

- **Lexer (`lexer.cpp/h`)** - Converts character stream into a token sequence
- **Parser (`parser.cpp/h`)** - Converts tokens into an abstract syntax tree (`ast.h`)
- **Evaluator (`evaluator.cpp/h`)** - Interprets AST into an `HSProblem` (objective, constraints, variables)
- **Runner (`runner.cpp/h`)** - Loads source, executes parsing/evaluation, and coordinates Harmony Search execution
- **HS Core (`hsalgorithm.cpp/h`)** - Executes Harmony Search using `HSProblem`
- **Experiment Logger (`ExperimentLogger.*`)** - Writes TXT, CSV, and JSONL logs asynchronously

---

## 2. Lexical Specification

### 2.1 Token Types (`token.h`)
- **Section keywords:** `[OBJ]`, `[VAR]`, `[CONST]`, `[FUNC]`, `[ST]`, `[END]`
- **Identifiers/Literals:** `IDENT`, `NUMBER_INT`, `NUMBER_FLOAT`
- **Keywords:** `max`, `min`, `int`, `any`
- **Operators:** `+ - * / ^`
- **Comparators:** `<= >= < > == != =`
- **Delimiters:** `(` `)` `[` `]` `,`
- **Range operator:** `..` (for example, `1..3`)
- **Others:** `END_OF_FILE`, `ILLEGAL`

### 2.2 Identifier Rules (`lexer.cpp`)
- First character: `[A-Za-z_]`
- Subsequent characters: `[A-Za-z0-9_]`

### 2.3 Numeric Literals
- Integer: `123` -> `NUMBER_INT`
- Float: `1.23`, `1e02`, `1.2e-3` -> `NUMBER_FLOAT`
- Exponent: optional `+/-` following `e` or `E`

### 2.4 Whitespace & Comments
- Whitespace and newlines are ignored by the lexer
- Comments start with `#` and continue to the end of the line

---

## 3. Grammar (EBNF/BNF Style)

### 3.1 Top-Level Structure
```
program       ::= { top_level_decl } end_stmt ;
top_level_decl ::= obj_decl | var_decl | const_decl | func_decl | st_decl ;
obj_decl      ::= "[OBJ]" ("max" | "min") expression ;
var_decl      ::= "[VAR]" identifier [ index_or_range ]
                  "," expression "," expression "," type ;
const_decl    ::= "[CONST]" identifier "=" expression ;
func_decl     ::= "[FUNC]" identifier "=" expression ;
index_or_range::= "[" INT [ ".." INT ] "]" ;
st_decl       ::= "[ST]" expression comparator expression ;
end_stmt      ::= "[END]" EOF ;

comparator    ::= "<=" | "<" | ">=" | ">" | "==" | "=" | "!=" ;
type          ::= "int" | "any" ;
```

### 3.2 Expressions
```
expression    ::= prefix { infix expression } ;
prefix        ::= IDENT
                | NUMBER_INT | NUMBER_FLOAT
                | "(" expression ")"
                | ("-") expression
                ;
infix         ::= "+" | "-" | "*" | "/" | "^" ;

identifier_tail ::= "(" [ expression { "," expression } ] ")"
                  | "[" expression "]"
                  | empty ;
```

### 3.3 Operator Precedence & Associativity
- `^` (power) - highest, right-associative
- `*` `/` - medium
- `+` `-` - lowest
- Unary `+` and `-` - prefix level

The parser handles right-associativity of `^` explicitly.

---

## 4. Sections (Semantic Rules)

### 4.1 `[OBJ]` Objective
- Must specify either `max` or `min` followed by a single expression
- Exactly one objective is required

### 4.2 `[VAR]` Variable Declaration
- Format: `[VAR] name[,index|range], lower, upper, type`
- **Index:** `x[1]` style single-index variable
- **Range:** `x[1..3]` expands into `x[1]`, `x[2]`, `x[3]`
- Bounds accept expressions, including aliases and constants
- `type`: `int` (integer) or `any` (continuous)

### 4.3 `[CONST]` Constant Alias
- Declares a named expression alias intended for constant-like reuse
- Format: `[CONST] NAME = expression`
- Names must not collide with built-in constants or other aliases

### 4.4 `[FUNC]` Expression Alias
- Declares a named reusable expression alias
- Format: `[FUNC] NAME = expression`
- This is **not** a parameterized user-defined function system
- Forms such as `tau(x1, x2) = ...` are not supported

### 4.5 `[ST]` Constraint
- Left and right sides may contain any expression
- Supported comparators: `<=`, `>=`, `==`, `=`, `!=`, `<`, `>`
- Violations are treated as hard constraints through infinite penalty
- Equality uses tolerance `|L - R| < 1e-9`

### 4.6 `[END]`
- Marks the logical end of the source
- Trailing code after `[END]` raises a parse error

---

## 5. Expressions & Functions

### 5.1 Built-in Constants (`func.cpp`)
- `pi`, `e`, `inf`

### 5.2 Built-in Functions
- Math: `abs`, `sqrt`, `exp`, `log`, `log10`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `sinh`, `cosh`, `tanh`, `floor`, `ceil`, `round`, `sign`
- Random: `rand()`

### 5.3 Aggregation Functions
- **`sum(i, start, end, expr)`**, **`product(i, start, end, expr)`**
- The first argument must be an identifier used as a loop variable
- `start` and `end` are evaluated and treated as integers
- Example: `sum(i, 1, 3, x[i]^2)`
- All indexed variables referenced in the expression must be declared

---

## 6. AST Model (`ast.h`)

Main nodes:

- `Program{ Objective* obj; vector<VarDecl*> vars; vector<ConstDecl*> consts; vector<FuncDecl*> funcs; vector<Constraint*> constraints; }`
- `Objective{ bool isMax; Expression* expr; }`
- `VarDecl{ string name; Expression* lower; Expression* upper; bool isInt; }`
- `ConstDecl{ string name; Expression* value; }`
- `FuncDecl{ string name; Expression* value; }`
- `Constraint{ Expression* left; TokenType comparator; Expression* right; }`
- Expression hierarchy:
  - `NumberExpr{ double value; bool isInt; }`
  - `IdentExpr{ string name; }`
  - `UnaryExpr{ TokenType op; Expression* expr; }`
  - `BinaryExpr{ TokenType op; Expression* left; Expression* right; }`
  - `FunctionCallExpr{ string name; vector<Expression*> args; }`
  - `IndexExpr{ string name; Expression* index; }`

### 6.1 Mermaid Class Diagram

![flowchart-classdiag](https://github.com/user-attachments/assets/83829b37-981d-44a1-89f6-f12c9e07446a)

---

## 7. Evaluation Semantics (`evaluator.cpp/h`)

- **Environment (`Env`)** uses `unordered_map<string, double>`
- Variable binding example: `env["x[1]"] = value;`
- Built-in constant lookup includes `pi`, `e`, and `inf`
- User-defined `[CONST]` and `[FUNC]` aliases are resolved dynamically
- Alias recursion is guarded; circular alias references raise runtime errors
- `[VAR] x[1..n]` expands into separate variables during problem construction
- Objective and penalty are compiled into callable lambdas
- Constraint violation returns infinite penalty

---

## 8. Error Handling (Common Cases)
- Syntax errors: unexpected section or token (`parser.getErrors()`)
- Duplicate or missing objective declarations
- Float index in range -> `Float Range is not supported.`
- Undefined indexed variable -> `Undefined variable access: 'x[i]'`
- Invalid alias declaration left-hand side
- Name conflicts between aliases and variables
- Circular alias reference detection

---

## 9. Integration with HS Core
- `buildHSProblem()` produces an `HSProblem` passed to the Harmony Search runner
- `.hsparm` defines HS parameters (`HMS`, `HMCR`, `PAR`, `MaxImp`, `N_Seg`)
- CLI options can override parameter-file values
- `runHarmonySearchFromFile()` loads source from disk, parses it, and returns `HSResult`
- `ExperimentLogger` can record TXT, CSV, and JSONL outputs during optimization

---

## 10. Extension Points
- **Language:** logic operators, parameterized user functions, vector or matrix literals
- **Functions:** add benchmark-specific functions or external registries
- **Types:** richer numeric typing and precision policies
- **Diagnostics:** richer source mapping, line and column tracing, and editor integration
- **Logging:** richer structured telemetry for GUI and benchmark pipelines

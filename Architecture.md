# HS‑L Architecture (Interpreter & Language Specification)

> This document describes the **interpreter architecture** and **language specification** of HS‑L from a developer’s perspective. It is based on the implementation of lexer, parser, AST, evaluator, and function modules.

---

## 1. Interpreter Overview

Processing pipeline:

![flowchart-architecture](https://github.com/user-attachments/assets/28e630cf-af46-46bd-b13c-f1f38dc21f5a)

- **Lexer (`lexer.cpp/h`)** – Converts character stream into a token sequence
- **Parser (`parser.cpp/h`)** – Converts tokens into an abstract syntax tree (`ast.h`)
- **Evaluator (`evaluator.cpp/h`)** – Interprets AST into an `HSProblem` (objectives, constraints, and variables)
- **HS Core** – Executes Harmony Search using `HSProblem` and parameters loaded from `.hsparm`

---

## 2. Lexical Specification

### 2.1 Token Types (`token.h`)
- **Section keywords:** `[OBJ]`, `[VAR]`, `[ST]`, `[END]`
- **Identifiers/Literals:** `IDENT`, `NUMBER_INT`, `NUMBER_FLOAT`
- **Keywords:** `max`, `min`, `int`, `any`
- **Operators:** `+ - * / ^`  
  **Comparators:** `<= >= < > == != =`
- **Delimiters:** `(` `)` `[` `]` `,`  
  **Range operator:** `..` (e.g., `1..3`)
- **Others:** `END_OF_FILE`, `ILLEGAL`

### 2.2 Identifier Rules (`lexer.cpp`)
- First character: `[A-Za-z_]`  
- Subsequent characters: `[A-Za-z0-9_]`

### 2.3 Numeric Literals
- Integer: `123` → `NUMBER_INT`
- Float: `1.23`, `1.`, `1e02`, `1.2e-3` → `NUMBER_FLOAT`
- Exponent: optional `+/-` following `e`/`E`

### 2.4 Whitespace & Comments
- Whitespace/newlines: ignored
- Comments: start with `#` and continue to end of line (supports nested `#`)

---

## 3. Grammar (EBNF/BNF Style)

### 3.1 Top-Level Structure
```
program       ::= obj_decl var_decl_list st_list end_stmt ;
obj_decl      ::= "[OBJ]" ("max" | "min") expression ;
var_decl_list ::= { var_decl } ;
var_decl      ::= "[VAR]" identifier [ index_or_range ] 
                  "," expression "," expression "," type ;
index_or_range::= "[" INT [ ".." INT ] "]" ;
 st_list      ::= { st_decl } ;
st_decl       ::= "[ST]" expression comparator expression ;
end_stmt      ::= "[END]" EOF ;

comparator    ::= "<=" | "<" | ">=" | ">" | "==" | "!=" | "=" ;

type          ::= "int" | "any" ;
```

### 3.2 Expressions
```
expression    ::= prefix { infix expression } ;
prefix        ::= id_expr
                | NUMBER_INT | NUMBER_FLOAT
                | "(" expression ")"
                | ("-") expression              // unary sign
                ;
infix          ::= "+" | "-" | "*" | "/" | "^" ;

id_expr ::= IDENT func_call_tail_opt ;
func_call_tail_opt ::= func_call_tail | ε ;
func_call_tail ::= "(" [ expression { "," expression } ] ")"
                | "[" expression "]" ;
```

### 3.3 Operator Precedence & Associativity
- `^` (power) – highest, **right-associative**
- `*` `/` – medium
- `+` `-` – lowest
- Unary `-` – prefix level

Parser enforces right-associativity of `^` by lowering next-precedence parsing depth.

---

## 4. Sections (Semantic Rules)

### 4.1 `[OBJ]` Objective
- Must specify either `max` or `min` followed by a single expression.
- Evaluator sets the `maximize` flag and compiles the expression into a callable objective function.

### 4.2 `[VAR]` Variable Declaration
- Format: `[VAR] name[,index|range], lower, upper, type`
- **Index:** `x[1]` style single-index variable
- **Range:** `x[1..3]` expanded dynamically into `x[1]`, `x[2]`, `x[3]`
- Bounds (`lower`, `upper`) accept expressions (including constants or functions)
- `type`: `int` (integer) or `any` (continuous)

### 4.3 `[ST]` Constraint
- Left and right sides may contain any expression
- Six comparators supported
- Evaluator assigns penalty `+∞` when constraints are violated
  - Equality uses tolerance `|L - R| < 1e-9`

### 4.4 `[END]`
- Marks the end of source. Any trailing code raises an error.

---

## 5. Expressions & Functions

### 5.1 Built-in Constants (`func.cpp`)
- `pi`, `e`, `inf`

### 5.2 Built-in Functions
- Math: `abs`, `sqrt`, `exp`, `log`, `log10`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `sinh`, `cosh`, `tanh`, `floor`, `ceil`, `round`, `sign`
- Random: `rand()` (based on `std::rand()`)

### 5.3 Aggregation Functions (Σ / Π)
- **`sum(i, start, end, expr)`**, **`product(i, start, end, expr)`**  
  First argument must be an identifier (loop variable). `start` and `end` are evaluated as integers.
- Loops evaluate `expr` by binding the loop variable into the environment.
- Example: `sum(i, 1, 3, x[i]^2)`
- All indexed variables (`x[1]..x[n]`) must be declared, otherwise `Undefined variable access` error.

---

## 6. AST Model (`ast.h`)

Main nodes:

- `Program{ Objective* obj; vector<VarDecl*> vars; vector<Constraint*> constraints; }`
- `Objective{ bool isMax; Expression* expr; }`
- `VarDecl{ string name; Expression* lower; Expression* upper; bool isInt; }`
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

- **Environment (Env):** `unordered_map<string,double>`
  - Variable binding: `env["x[1]"] = value;`
  - Constant lookup: from built-in table (`pi`, `e`, `inf`)
- **Expression evaluation:** recursively visits AST nodes; all types converge to `double`
- **Variable expansion:** `[VAR] x[1..n]` → expands to `x[1]..x[n]`
- **Objective:** stored as `std::function<double(const vector<double>&)> objective`
- **Penalty:** constraint violation → returns `+∞`
- **Comparator tolerance:** `EQ`/`NEQ` use `1e-9` tolerance

---

## 8. Error Handling (Common Cases)
- Syntax errors: unexpected section/token (`parser.getErrors()`)
- Type errors: float index in range → `Float Range is not supported.`
- Reference errors: undefined `x[i]` → `Undefined variable access: 'x[i]'`
- Missing brackets or commas: `Expected ')' ...`, `Expected ']' ...`

---

## 9. Integration with HS Core
- `buildHSProblem()` produces an `HSProblem` passed to the Harmony Search Runner.
- `.hsparm` file defines HS parameters (HMS, HMCR, PAR, MaxImp, N_Seg) loaded at initialization; CLI overrides possible.

---

## 10. Extension Points
- **Language:** add logic operators, ternary, `let` bindings, vector/matrix literals.
- **Functions:** extend with benchmark test functions (Ackley, Griewank, etc.) or user-defined registries.
- **Types:** introduce mixed numeric typing and precision policies.
- **Diagnostics:** add line/column tracing, syntax highlighting, and verbose debug output.

---


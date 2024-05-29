# RUPTA Design

## Plug into the Rust Compiler

RUPTA is plug into the the Rust Compiler, i.e. [`rustc`](https://doc.rust-lang.org/rustc/what-is-rustc.html), implemented as a call back invoked as part of the rust compilation. 

Running `rustc` with a customized callback is simple: 
```rust
let compiler = rustc_driver::RunCompiler::new(&at_args, &mut callbacks);
compiler.run()
```

Plugging into the existing Rust compiler offers obvious advantanges: RUPTA does not have to do scanning, parsing, macro expansion, type analysis and syntactic desugaring. RUPTA has access to the compiler's symbol table and can leverage the compiler to de-virtualize functions. Furthermore, RUPTA can smoothly integrates with Cargo, the official Rust package manager, avoiding us from concerns related to handling project dependencies. 

## Use MIR

The Rust compiler processes Rust programs through various Intermediate Representations (IRs): [High-level IR (HIR)](https://rustc-dev-guide.rust-lang.org/hir.html), [Mid-level IR (MIR)](https://rustc-dev-guide.rust-lang.org/mir/index.html), and [LLVM IR](https://llvm.org/docs/LangRef.html). 
RUPTA analyzes the MIR, which features structured format and rich type information. 

MIR reduces Rust down to a simple core, removing a lot of complexity that is orthogonal to static analysis. It is tailored specifically for the Rust language and higher-level than LLVM IR, making it easier to reason about Rust-specific constructs and concepts. Due to these advantages, MIR is more favored for Rust analysis. 

We expect that the analysis results of RUPTA can be more readily accessible by other analysis tools. 

## Whole Program Analysis

RUPTA is designed as a whole program analysis. Given a target to analyze, RUPTA starts from an entry point (defaulting to the `main` function if not explicitly provided) and analyzes all the functions reachable from this point, including those in dependencies or libraries the analyzed project uses.

Since it is necessary for RUPTA to resolve calls in reachable functions, it can lead to incomplete analysis when specifying a generic function as an entry point.

## Call Graph Construction

RUPTA constructs a call graph on-the-fly during the analysis, the same as many other pointer analysis frameworks. 

### Dynamic Dispatch

Rust supports [`dynamic dispatch`](https://doc.rust-lang.org/1.8.0/book/trait-objects.html#dynamic-dispatch) through [`dynamic trait objects`](https://doc.rust-lang.org/reference/types/trait-object.html), which refer to values of any type that implement a given trait. Virtual functions called on dynamic trait objects are resolved at runtime, based on the actual type the objects refer to. In addition, Rust supports function pointers for dynamic runtime function invocation.

In this analysis, RUPTA discover new potential targets for indirect function calls based on the points-to information computed for pointer variables, including pointers to dyanmic trait objects and function pointers. 

### Generic Functions

[Generic data types](https://doc.rust-lang.org/book/ch10-01-syntax.html) remain in Rust MIR, introducing additional complexities in pointer analysis. Rust’s type system provides robust compile-time reasoning for generic types. This enables a whole program analysis on
Rust MIR to fully resolve generic data types in a program. 

RUPTA determines the real types of the generics during analysis, treat generic functions with different concrete types as different function instances and analyze them separately. 

## Memory Model

RUPTA represent variables and abstract memory objects using [`Path`](https://rustanlys.github.io/docs/rupta/mir/path/struct.Path.html), which closely resembles a [`Place`](https://doc.rust-lang.org/beta/nightly-rustc/rustc_middle/mir/syntax/struct.Place.html) in MIR. 
An object with a struct type is modelled with all its field information including the [projection](https://doc.rust-lang.org/beta/nightly-rustc/rustc_middle/mir/syntax/enum.ProjectionElem.html) and type for each field.

### Pointer Assignment Graph (PAG)

RUPTA transforms Rust MIR statements into a graph representation, [`PAG`](https://rustanlys.github.io/docs/rupta/graph/pag/struct.PAG.html). Each node ([`PAGNode`](https://rustanlys.github.io/docs/rupta/graph/pag/struct.PAGNode.html)) in the graph represents either pointer variables or abstract memory locations while each edge ([`PAGEdge`](https://rustanlys.github.io/docs/rupta/graph/pag/struct.PAGEdge.html)) represents a constraint between two ndoes. We classify PAG edges into [difference categories](https://rustanlys.github.io/docs/rupta/graph/pag/enum.PAGEdgeEnum.html).  

The PAG serves as the central data structure in RUPTA, capturing the flow of pointer values and their potential targets throughout the program. RUPTA propagates points-to information along the PAG edges.
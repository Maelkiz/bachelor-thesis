## Bringing Mojo-Based Creative Coding to the Browser

This project proposes the design and implementation of a web-compatible backend for [Create](https://github.com/create-framework/create), an existing creative coding framework written in Mojo (created by me).

By leveraging Mojo’s LLVM-based compilation infrastructure to target WebAssembly (WASM) and mapping Create’s platform abstractions to browser APIs such as the DOM, HTML Canvas, and Web Audio API, the project aims to enable existing Create programs to run directly in web browsers without requiring source-code modifications. 

This would make creative coding projects more accessible and easier to distribute, while retaining the benefits of native compilation for desktop applications.

### Research question

How can a native Mojo-based creative coding framework be adapted to run in web browsers through WebAssembly while preserving its existing programming interface, functionality, and runtime performance?

### Motivating example

**Before — building a native desktop application:**

```bash
create build --target native
```

**After — building a browser-compatible application:**

```bash
create build --target web
```

The proposed web target would generate a self-contained, statically hostable bundle:

```
dist/
├── index.html
├── create.js
└── program.wasm
```

The same Create program could thereby be distributed as either a native executable or an interactive web application, without requiring the programmer to write platform-specific code.

### Implementation and evaluation

The project would involve investigating the feasibility of compiling Mojo to WebAssembly, adapting the runtime, implementing WebAssembly–JavaScript interoperability, and designing a browser-compatible backend for Create.

An existing experimental project, [mojo-wasm](https://github.com/lee101/mojo-wasm), has already demonstrated the feasibility of compiling Mojo to WebAssembly by retargeting its LLVM IR, using Clang and providing a minimal replacement runtime. This provides a promising technical starting point, although further investigation would be required to support Create’s runtime and dependencies.

I would use coding agents would to accelerate the implementation of browser-specific API mappings, with their output subject to manual review and systematic testing.

The exact scope is up for negotiation. However, I would propose the initial implementation could focus on a representative subset of Create’s API, including rendering, input handling, and program lifecycle management, with broader API coverage pursued as time permits.

The resulting implementation would be evaluated against the existing native backend in terms of source-code compatibility, feature parity, runtime performance, and interoperability overhead.

## Design and Implementation of a Domain-Specific Language

This project proposes the design and implementation of a domain-specific language for [Create](https://github.com/create-framework/create), an existing creative coding framework written in Mojo (created by me).

Inspired by [Processing](https://processing.org/)’s relationship with Java, the language would transpile to Mojo, reducing boilerplate and introducing domain-specific syntax and abstractions that make creative coding more intuitive, concise, and readable, while retaining the performance benefits of Mojo.

### Research question

How can a domain-specific language improve the expressiveness and accessibility of creative coding while preserving the functionality and performance of its underlying framework?

### Motivating example

**Before — conventional Mojo with Create:**

```mojo
from create import *

@fieldwise_init
struct MyApp(Program):
    var greeting: String
    var position: Point

    @staticmethod
    def create(mut context: Context, mut canvas: Canvas) raises -> MyApp:
        return MyApp("Hello, world!", (0, 0))

    def update(mut self, mut context: Context, mut canvas: Canvas) raises:
        canvas.font_size(48)
        canvas.text(self.greeting, self.position)

def main() raises:
    run[MyApp]("Hello")
```

**After — proposed Create DSL:**

```mojo
var greeting = "Hello, world!"
var position: Point = (0, 0)

create:
    title("Hello")

update:
    font_size(48)
    text(greeting, position)
```

The proposed syntax illustrates how structural boilerplate, explicit lifecycle management, and repetitive parameter passing could be abstracted away, allowing programmers to focus on creative expression.

### Implementation and evaluation

The project would involve language design, grammar specification, parsing, semantic analysis, and source-to-source compilation.

The resulting language would be evaluated against conventional Mojo-based Create programs in terms of expressiveness, code complexity, usability, and runtime performance.


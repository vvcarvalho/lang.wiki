# Motivation

When developing a new programming language, one of the crucial decisions to make is selecting the appropriate host language for the stage 1 of the compiler, in this case an interpreter. The host language plays a vital role in providing the necessary tools, performance, and ecosystem to build a robust and efficient compiler quickly.

In this page, we will compare three popular, so called "system" programming languages: C, Zig, and Rust. We will evaluate them based on various criteria in order to aid the decision for picking one and creating the stage 1 interpreter.

## Criteria

The following criteria will be used to assess the suitability of each host language:

1. *Safety*: Assess the language's support for memory safety, error handling, and prevention of common programming errors.
2. *Tooling*: Examine the availability and quality of development tools, debuggers, profilers, and build systems.
3. *Ecosystem*: Analyze the maturity and size of the language's ecosystem, including libraries, frameworks, and package managers.
4. *Community*: Consider the community support, active development, and availability of learning resources.

### What about performance and interoperability?

1. Picking any non-performant language implementation would be terrible for the adoption of the language in real world uses. All languages analyzed here are in the same ballpark of performance but with different safety guarantees. 
2. All serious implementations should consider interoperability with the C ABI, for better or worse. As long as it is the target for interoperability, picking any host language which doesn't have strong C interop is a fool's errand.

## Decision Matrix

| Criteria      | C          | Zig        | Rust       |
| ------------- | -----------| -----------| -----------|
| Safety        | Bad            | Okay            | Best            |
| Tooling       | Okay            | Great            | Great            |
| Ecosystem     | Great            | Good            | Great            |
| Community     | Best            | Good            | Great            |
| Interoperability |   -       | Great            | Good            |

## Evaluation

### Safety

- C: C lacks built-in safety features, which makes it prone to memory bugs, buffer overflows, and undefined behavior if not carefully managed. The error handling capabilities of C are also antiquated.
- Zig: As part of modern languages, provides more safety features. It still allows for a few footguns. For example, using stack allocated memory. Error handling is not optional and nulls must be handled.
- Rust: Rust is known for its strong focus on safety. It enforces strict ownership and borrowing rules, preventing common programming errors such as null pointer dereferences and data races.

### Tooling

- C: C has a long-standing history and extensive tooling support, including debuggers, profilers, and build systems. It benefits from mature development tools. It also has many build systems to pick from.
- Zig: Zig provides it's own tooling, centralized by the language implementation in the form of `zig build`. Although not as mature as C or Rust, it provides sane defaults and is easy to learn. It can also compile any C dependencies and easily cross-compile between platforms and ABIs.
- Rust: Rust boasts a robust tooling ecosystem, featuring a powerful package manager called Cargo, excellent documentation, and support for unit testing and benchmarking. Also has support for cross compilation.

### Ecosystem

- C: C has a vast ecosystem, with numerous libraries and frameworks available for various domains.
- Zig: While Zig's ecosystem is relatively new, it is rapidly growing, and many useful libraries are being developed. It also allows direct interfacing with C libraries.
- Rust: Rust has a thriving ecosystem with a rich collection of libraries for different purposes. Its package manager, Cargo, simplifies dependency management and project setup. It can also interface with C codebases, though not all C libraries are easily accessible. Finding an equivalent Rust package may be necessary.

### Community

- C: Oldest and most mature. Everyone knows C and resources are vast.
- Zig: Growing community, the language is picking up momentum but still the smallest. The amount of resources are the smallest. However the language is small, like C, and anyone with experience should be easily be able to pick it up.
- Rust: Rust has gained substantial popularity quickly. It offers comprehensive learning resources and helpful forums. People seem to love it, to concerning degrees (just look at the memes).

### Interoperability

- C: King.
- Zig: Zig emphasizes compatibility with C, allowing direct use of C libraries and easy integration with existing C codebases. There are issues with using C macros, however.
- Rust: Rust provides Foreign Function Interface (FFI) capabilities to interface with C and other languages. It allows calling C functions directly and includes tools for generating bindings to C libraries. However calling C code *may* break some guarantees that Rust relies on, some community members dislike the use of `unsafe` which might be unavoidable for performance or functionality reasons.

## Other factors

### Memory Allocation

One of the goals of the language is to not get in the way of the programmer. Naturally, garbage collection (GC) is well suited to that goal. GCs also have a very positive impact in the reliability and safety of programs. However, they are not a panacea. Especially when dealing with high performance, low latency systems. Memory allocation must have other less automatic solutions that are still ergonomic to use. For example, arena allocation.

While both C and Rust can have different memory allocators, the design of Zig is made from the ground up with it in mind. We can take advantage of a standard interface that's being extensively used and tested to provide both automatic and semi-automatic memory management solutions.

### Language Features

Rust and Zig, being more modern languages, boast a more extensive standard library than C. Both Rust and Zig have [algebraic data types](https://en.wikipedia.org/wiki/Algebraic_data_type), which make developing easier in many cases. They provide modern features for dealing with memory management like RAII in Rust and the `defer` keyword in Zig and straightforward, compiler enforced error handling.  Portable SIMD is an experimental feature on both.

Data structure layout in Rust is similar to C, and the Rust type system ensures edge cases are handled ([sometimes to the detriment of the programmers sanity](https://rust-unofficial.github.io/too-many-lists/)). Zig makes ergonomic neat features like [arbitrary length integer types](https://ziglang.org/documentation/master/#Integers) easier to use, and is growing a very robust compile-time meta system to handle interfaces and types. Both Zig and Rust provide more advanced ways to do compile-time computation. Rust also has an edge by providing a [macro system](https://doc.rust-lang.org/reference/macros.html). [Undefined](https://ziglang.org/documentation/master/#Undefined-Behavior) [behavior](https://doc.rust-lang.org/reference/unsafety.html) is also much more explicit in both languages.

Both languages provide built-in testing features, and a sane CLI interface for building, releasing and testing packages.

 

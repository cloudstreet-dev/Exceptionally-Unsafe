# Exceptionally Unsafe

**Exception safety, properly. And the same problem under a dozen other names.**

**[Read online at cloudstreet-dev.github.io/Exceptionally-Unsafe](https://cloudstreet-dev.github.io/Exceptionally-Unsafe/)**

## About This Book

Exceptions are invisible GOTOs to unguessable destinations. Most working engineers cannot precisely state the difference between the no-throw guarantee, the basic guarantee, and the strong guarantee — and most code that claims one provides another. This book fixes the vocabulary, shows the mechanics, and then drags the same problem out of every dark corner it likes to hide in: concurrent code, smart-contract reentrancy, signal handlers, kernel interrupts, database transactions, distributed sagas.

The reader is assumed to already know what `try` and `catch` look like. The book starts where most books stop.

Code in C++ where the language is the canonical battleground, with Java, Python, C#, Rust, Go, JavaScript, and Common Lisp where the language matters. Chapter 6 is Common Lisp — non-negotiable, because the condition system makes possible things `try`/`catch` cannot.

## Table of Contents

### Part I: The Mechanism
- [Introduction](src/introduction.md)
- [The Invisible GOTO](src/ch01-the-invisible-goto.md)
- [The Three Guarantees](src/ch02-the-three-guarantees.md)
- [RAII (and What It Doesn't Solve)](src/ch03-raii.md)
- [Strong Guarantee Patterns](src/ch04-strong-guarantee-patterns.md)

### Part II: The Languages
- [Exception Safety Across Languages](src/ch05-across-languages.md)
- [The Common Lisp Condition System](src/ch06-condition-system.md)

### Part III: Where The Problem Hides
- [Exception Safety in Concurrent Code](src/ch07-concurrent-code.md)
- [The Reentrancy Connection](src/ch08-reentrancy.md)
- [Other Places This Problem Hides](src/ch09-other-places.md)

### Part IV: Practice
- [Tooling](src/ch10-tooling.md)
- [A Field Guide to Failure](src/ch11-field-guide-to-failure.md)
- [What To Actually Do](src/ch12-what-to-actually-do.md)

## Building Locally

```sh
cargo install mdbook
mdbook serve --open
```

## License

CC0 1.0 Universal — public domain dedication. Take it, fork it, ship it, claim it as your own. See [LICENSE](LICENSE).

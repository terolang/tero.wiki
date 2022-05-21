> This article is a work in progress

Tero does not have a fixed syntax, and instead adopts a configurable approach to it's syntax. Expressions are defined as a set of options in a configuration file that is supplied to the compiler. A default, or official syntax design is shipped with the compiler, and is used in all documentation. This is defined here, alongside the configurable options.

## Comments

Comments serve as a way to document source code. There are two types of comments in Tero.

1. Single-line comments - These are defined with a leading set of symbols.
2. Multi-line comments - These are defined by a pair of strings. One defining an opening comment, and the other defining a closing comment.

Single-line comments are defined in the official syntax like so.

```
// This is a single-line comment
```

Multi-line comments are defined in the official syntax like so.

```
/*
 This is a multi-line comment
 I can write documentation forever
*/
```

## Strings

Strings are defined in the official syntax using pairs of `"`.

```
"This is a string"
```

## Numbers

The official syntax supports the commonly used Arabic numerals, but configuration will support not only different characters, but also different base systems.

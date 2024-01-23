# Lexing

Lexing is the first part of defining the **syntax** of a language. Syntax is concerned with the shape or form of code, and is contrasted with semantics: the meaning of the code. Lexing categorizes the characters of a program into a stream of tokens.

Tokens are analogous to words, and are usually represented as a tuple of a category (or type) and lexeme (or string. For instance,  `<integer, "738">`.

Lexing occurs before parsing in the "reading" part of a REPL.


See Also: [[StateMachines]]
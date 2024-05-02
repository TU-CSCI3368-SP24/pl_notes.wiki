**italics are things I want to improve**

# Introduction to Lexing/Parsing Tools

There are a lot of options for lexing/parsing tools (that I will hereafter refer to only as tools), but the number of parsers far outweighs the number of lexers. (There is no source, this is just my observation.) My _hypothesis_ is that this is because lexers can be pretty easily implemented in most programming language using regular expressions and/or DFAs (deterministic finite state automatons). Additionally, there are a lot more variations in the ways a parser can be implemented (specifically variations that change how easy the parser is to write and how efficient it is). I'm not gonna dive into this too much, except for where it is necessary to explain my parser examples. 

[Source0](https://en.wikipedia.org/wiki/Comparison_of_parser_generators)

# Brief Overview of Alex and Happy as Tools

[Source 0.1](https://haskell-alex.readthedocs.io/en/latest/) [Source 0.2](https://haskell-happy.readthedocs.io/en/latest/using.html)

# Lexers

## RegEx in Java

[Source1](https://stackoverflow.com/questions/16791484/basic-lexer-with-regex-written-in-java)

## Flex (C) 

[Source2](https://en.wikipedia.org/wiki/Flex_(lexical_analyser_generator)) [Source3](https://www.geeksforgeeks.org/flex-fast-lexical-analyzer-generator/)


# Parsers

## (GNU) Bison (C,C++,Java)

[Source4](https://en.wikipedia.org/wiki/GNU_Bison) [Source5](https://www.gnu.org/software/bison/)

## Lemon (C)

[Source6](https://en.wikipedia.org/wiki/Lemon_(parser_generator)) 
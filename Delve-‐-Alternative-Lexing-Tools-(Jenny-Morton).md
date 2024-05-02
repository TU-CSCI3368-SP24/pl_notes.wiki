
# Introduction to Lexing Tools

There are a lot of options for lexing/parsing tools (that I will hereafter refer to only as tools), but the number of parsers far outweighs the number of lexers. (There is no source, this is just my observation.) My theory is that this is because lexers can be pretty easily implemented in most programming language using regular expressions and/or DFAs (deterministic finite state automatons). Additionally, there are a lot more variations in the ways a parser can be implemented (specifically variations that change how easy the parser is to write and how efficient it is). 

However, because I am lazy, I'm just gonna look at a couple of lexing tools I found. 

( [Wikipedia Page on Parsing Tools](https://en.wikipedia.org/wiki/Comparison_of_parser_generators) )






# Brief Overview of Alex as a Lexing Tool

I won't spend long on this, since everyone here has used Alex and Happy extensively at this point. 

## Alex

In an Alex file, everything in curly braces {} is Haskell code. There are three main sections of every Alex file: the Definition section, the Macro section, the Token section, and the scanTokens definition. In the Definition section, you can import Haskell modules, define the generated Haskell file as a module, and define anything you want to use later on in the file. In the Macro section, you can make any macro you want using regular expressions. In the Token section, you match the input with what token you want it to be. In the scanTokens definition, you define the scanTokens function. 

Below is my code for Lexer.x for British v1. 

`{`
`module Lexer where`
`import Parser`
`import Debug.Trace`
`}`
`%wrapper "basic"`

`$digit = 0-9`
`$alpha = [a-zA-Z]`

`tokens :- `
  `\*                        {const MultTok}`
  `\+                        {const PlusTok}`
  `\-                        {const SubTok}`
  `\/                        {const DivTok}`
  `\%                        {const ModTok}`
  `\^                        {const ExpTok}`
  `sqrt                     {const SqrtTok}`
  `\(                        {const LPTok}`
  `\)                        {const RPTok}`
  `ifz                        {const IfzTok}`
  `then                        {const ThenTok}`
  `else                        {const ElseTok}`
  `MS                        {const MSTok}`
  `MR                        {const MRTok}`
  `$white                   ;`
  `\-\- .*                   ;`
  `\-? $digit+              { IntTok . read }`
  `\-? $digit*\.$digit+     { RealTok . read }`
  `pie                      {const PieTok}`
  `fee                      {const FeeTok}`
  `phi                      {const PhiTok}`
  `mole                     {const MolTok}`

`{`

`scanTokens :: String -> Maybe [Token]`
`scanTokens str = go ('\n',[],str)`
  `where go inp@(_,_bs,str) =`
          `case alexScan inp 0 of`
                `AlexEOF -> Just []`
                `AlexError err ->  Nothing`
                `AlexSkip  inp' len     -> go inp'`
                `AlexToken inp' len act -> fmap ((act (take len str)):) (go inp')`
`}`

( [Alex Documentation](https://haskell-alex.readthedocs.io/en/latest/) )







# Lexers

## RegEx in Java

And here is a great example of how lexers can easily be made in most programming languages using regular expressions!

( [StackOverflow Example](https://stackoverflow.com/questions/16791484/basic-lexer-with-regex-written-in-java) )

## Flex (C) 

Flex has a very simple structure for its lexers, which is pretty similar to Alex: a Definition section, a Rules section, and a Code section. In the Definition section, you can define variables that you want to use in the other sections, as well as import any C libraries you may want to use. In the Rules section, you have the regular expression pattern matching. In the Code section, you can write any code that you want to run after the input has been lexed. 

**Below is some example code with explanations of it commented out.**

`/*** Definition Section has one variable`
`which can be accessed inside yylex() `
`and main() ***/`
`%{`
`int count = 0;`
`%}`

`/*** Rule Section has three rules, first rule `
`matches with capital letters, second rule`
`matches with any character except newline and `
`third rule does not take input after the enter***/`
`%%`
`[A-Z] {printf("%s capital letter\n", yytext);`
	`count++;}`
`.	 {printf("%s not a capital letter\n", yytext);}`
`\n {return 0;}`
`%%`

`/*** Code Section prints the number of`
`capital letter present in the given input***/`
`int yywrap(){}`
`int main(){`

`// Explanation:`
`// yywrap() - wraps the above rule section`
`/* yyin - takes the file pointer `
	`which contains the input*/`
`/* yylex() - this is the main flex function`
	`which runs the Rule Section*/`
`// yytext is the text in the buffer`

`// Uncomment the lines below `
`// to take input from file`
`// FILE *fp;`
`// char filename[50];`
`// printf("Enter the filename: \n");`
`// scanf("%s",filename);`
`// fp = fopen(filename,"r");`
`// yyin = fp;`

`yylex();`
`printf("\nNumber of Capital letters "`
	`"in the given input - %d\n", count);`
`return 0;`
`}`


**Below is what would be typed in the terminal to run said code, and what the result would be.**

`flex filename.l`
`gcc lex.yy.c`
`./a.out`
`I44Bgu`
`I capital letter`
`4 not capital letter`
`4 not capital letter`
`B capital letter`
`g not capital letter`
`u not capital letter`
`Number of Capital letters in the given input - 2`

( [Wikipedia Page on Flex](https://en.wikipedia.org/wiki/Flex_(lexical_analyser_generator)) , [GitHub Page on Flex](https://github.com/westes/flex/tree/master) , [GeeksForGeeks Page on Flex](https://www.geeksforgeeks.org/flex-fast-lexical-analyzer-generator/) )


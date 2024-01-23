DFA uses a transition function (one input to one output), while NFA uses a transition relation (one input to some number of outputs). 


Noam Chomsky tried to formally describe natural languages (English, French, etc.) and failed miserably. However, through this effort, he created a hierarchy of languages that are very useful for computer scientists. The hierarchy, from simplest to most complex is: Regular, Context Free, Context Sensitive/Recursive, and Recursively Enumerable Languages. Regular Languages can be recognized by finite state automata, which is the simplest 'machine'. Recursively Enumerable Languages can only be recognized by Turing Machines. [See Theory for more information.]


Defining regular expressions (RE)     //regular expressions describe regular languages (I think, don't rat me out to Dr. Myers if I'm wrong)

-if a ∈ Σ, then a is a RE

-if ρ and θ are REs     then ρθ is a RE (concatenation)

     and ρ|θ is a RE (options)

     and ρ* is a RE (any number of ρ concatenated together)


〚aab〛is equivalent to {aab}, or the language containing only the string aab

〚a|a|b〛is equivalent to {a,b}, or the language containing only the elements a and b

〚a*〛is equivalent to {ε,a,aa,aaa,aaaa,...}, or the language containing any number of a's, including none     ε is the empty string

[a-z] =〚a|b|c|...|z〛

ρ+=ρρ*     //the + is supposed to be a superscript

∙=choice between all elements of Σ     //not a period., a dot in the middle of the line


examples: 

integers with no leading 0s = 0 | ([1-9][0-9]*)

doubles not starting or ending with a decimal = (ints)|(ints).(ints)

even number of a's = (aa)*

even number of a's with the alphabet {a,b,c} = [b-z]* (a [b-z]* a)* [b-z]*


*check the github to see the lexer we made together*

Haskell note: const is function that ignores its input and returns what you tell it to
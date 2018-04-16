Welcome to the Eels wiki!

# What is Eels! ?

The Eels! (meta)compiler is intended to supersede the aging duo lex/flex + yacc/bison

Eels! is a compiler of compilers. You write the grammar+actions that define your language using the Eels! format and store it in an .eels file, then invoke Eels! on this file:

eels myLanguage.eels

and the Eels! compiler will output a single file myLanguage.cpp, which you can compile using the standard g++ compiler for your favourite flavour of POSIX-compliant OS. So the toolchain will look like

myLanguage.eels -> [eels compiler] -> myLanguage.cpp -> [g++ compiler] -> myLanguage(.exe)

you can specify the flag -build to directly create an executable file

eels myLanguage.eels -build

additional flags:

-nomain:  will not produce a main function in myLanguage.cpp, if you intend to compile this as a library. If used in conjunction with the -build flag, a static library will be produced

# What does a .eels file look like

The Eels! compiler does not require two separate files for lexical and grammar parsing.

This is a sample code for a very simple integer calculator:

`Integer := 0-9+`

`addition := expression "+" expression`

`substraction := expression "-" expression`

`expression := Integer || addition || substraction || "(" expression ")"`

`program := expression*`

`root<-program`

`on Integer {`

  `$$.int_value = $1.parseInt()`

`}`

`on addition {`

  `$$.int_value = $1.int_value + $3.int_value`

`}`

`on substraction {`

  `$$.int_value = $1.int_value - $3.int_value`

`}`

`on expression {`

 `if(#<4) {`
   `$$.int_value = $1.int_value`
 `}`
 `if(#==4) {`
   `$$.int_value = $2.int_value`
 `}`
 `out << "Expression value: " << $$.int_value`

`}`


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



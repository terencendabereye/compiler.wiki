# `$ ` : line is assembly
Placed at the beginning of a line followed by a space.
Indicates that the line corresponds to one line of assembly.
Find the info on the assembly [here](https://github.com/terencendabereye/compiler/wiki/Assembly-Code-Manual).
***

# `@` : address
Indicates that the following hexadecimal number represents a 16-bit address.
eg;
`goto @12`
***

# `%` : variable
Precedes, and is part of, a variable name
eg;
`set %count 12`
***
# `#` : hexadecimal value
Precedes a hexadecimal value, and indicates to the compiler that the value is a hex-value.
eg;
`set @11 #ff`
***

# no prefix
Absence of a prefix indicates decimal.
A value without a prefix is interpreted as decimal.
eg;
`set @3f 41`
***

#`: ` : label
Placed at the begging of a line to indicate a label.
Once a label has been defined, it can be jumped to further along in the program.
***
# `var` : Create variable or Initialise variable
This function creates a variable and can initialise the variable with data.

## Usage
`var x y z`
is
"_let x at y be z_"
where;
* _x_ is variable name
* _y_ is memory address where this variable is located
* _z_ is optional initialisation value. Can be raw value(hex or dec), variable, or memory address

eg;
* `var %(varName) @(memoryAddress)`
* `var %(varName) @(memoryAddress) #(hexValue)`
* `var %(varName) @(memoryAddress) (decValue)`
* `var %(varName) @(memoryAddress) %(otherVarName)`
*** 

# `free` : Forget variable
This is used to forget a variables assignment.
These assignments only exist within the compiler. Therefore this has no effect on the related memory address.


Use this first before reassigning an already existing variable.
Otherwise the compiler will throw an error.

## Usage
`free x`
is
"_forget x_"
where;
* _x_ is variable name

eg;
* `free %(varName)`
***

# `set` Assign data to variable


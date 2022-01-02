Vectors are one-dimensional arrays that can store either strings, numbers or logicals. For instance, we can create a numerical vector called "num": 

`num <- c(1, 3, 5, 7)`

We use an accessory function c() to combine individual values into a single variable. 

Or, we can create a vector of strings (letters), called "str": 

`str <- c("My", "name", "is", "Dmitri")`

Pay attention that when dealing with strings, you must always enclose the string in quote marks. You can either use single quote ' ' or double quote " ", as long as you don't mix the two kinds of quotes in one expression. 

You cannot mix numbers and strings within one vector. If you do, R will automatically treat any numeric value as a string, which can be confirmed by using the class() function. 

`mix <- c("The number 5 will be treated as a string", 5)`

`class(mix)`

will produce "character". 


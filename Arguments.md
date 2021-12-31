Arguments to a [function](https://github.com/DmitriKazmin/R.class/wiki/Functions) generally include input data (typically a variable or variables) and modifiers. Modifiers control the behavior of the function. For instance, the function paste() in the below example merges the contents of variables a, b and c. "sep" is a modifier, that controls the separator between the contents of a, b and c. We can assign any value to it, such as space: 

`paste(a, b, c, sep = " ")`

tab: 

`paste(a, b, c, sep - "\t")`

or a string, in this case the word cooties: 

`paste(a, b, c, sep = "cooties") `

Arguments to a function are always separated by a comma. For improved readability you can insert a newline (press enter) after any comma in the list of arguments. For instance, 

`l <- list(c(1:10), letters[2:15], a, b, c, "MyFirstName")`

and 

`l <- list(c(1:10), 
letters[2:15], 
a, 
b, 
c, 
"MyFirstName")`

will produce the exact same output. 

Data in R is stored in variables. Variables can be of different types, according to the types of data we want to store in it. 

There are the following types of data (and the corresponding types of variables) in R: 

* Scalars
* Vectors
* Matrices
* Data frames
* Lists

### Scalars

Scalars is the simples type of data. A variable of the type scalar contains only one value, which can belong to any of the five classes. For instance, 

` a <- 5`
` b <- "Hello world" `
` c <- TRUE `

Each one of these variables contains one value, and is a scalar. 

### Vectors

[Vectors](https://github.com/DmitriKazmin/R.class/wiki/Vectors) are one-dimensional arrays of data, which can have anywhere from 2 to a (theoreticallY) infinite number of values stored in it. To create a vector we use the c() function: 

` myVector <- c(1, 2, 3, 4, 5)` 
` myOtherVector <- c("My", "Name", "is", "Dmtiri") `

In the examples above we have created a vector of a class "integer" and a vector of a class "character". 

Importantly, you cannot mix the values of different classes in the same vector in R. If you are creating a logical vector, you cannot add anything but TRUE or FALSE values to it. If you are creating a numeric vector, every element must be a real number. 

### Matrices

[Matrices](https://github.com/DmitriKazmin/R.class/wiki/Matrix) are two-dimensional arrays of data, with data arranged in rows and columns. You can think of a matrix as a vector, that has been folded x times, where x is the number of columns in the matrix. Just as with vectors, a matrix can hold only the data of the same class. 

Here we create a numeric matrix, and give rows and columns some names: 

`mat.2 <- matrix(nrow = 5, ncol = 7, c(1:35))`
`row.names(mat.2) <- c("Annie", "Bob", "Charlie", "Douglas", "Eva")`
`colnames(mat.2) <- c("Weight", "Height", "Number.of.fingers", 
                     "Number.of.teeth", "Number.of.whiskers", 
                     "Grade.test.1", "Grade.test.2")`

### Data frames

[Data frames](https://github.com/DmitriKazmin/R.class/wiki/Data-frames) are similar to matrices, as they are also two-dimensional arrays of data, but, unlike matrices, each column in a data frame can hold values of a different class. However, in each column you can only store values of the same class. That is, column 1 can hold logical values, but they all have to be logical, column 2 can hold integers, but all values have to be integers, etc. 

Here we create an empty 4x6 data frame with pre-defined data classes in each column, and at the same time we name the columns: 

`df <- data.frame("Name" = factor(4), 
                 "Age.years" = integer(4), 
                 "Weight.lb" = numeric(4), 
                 "Height.cm" = numeric(4), 
                 "Grade" = character(4), 
                 "Blonde" = logical(4))`

To refer to a column in a data frame, we use the dollar sign $, like this: 

`
df$Name <- c("Mary", "John", "Agnes", "Bob")
df$Age.years <- c(17, 16, 19, 18)
df$Weight.lb <- c(115, 180, 135, 163)
df$Height.cm <- c(150, 182, 165, 190)
df$Grade <- c("A", "A", "B", "C")
df$Blonde <- c(TRUE, TRUE, FALSE, FALSE)
`

### Lists

[Lists](https://github.com/DmitriKazmin/R.class/wiki/Lists) are linear structures that can contain characters, numbers, vectors, logicals, matrices, data frames or other lists. 

Here we create a list of two elements: 

`
myList <- list(letters[1:10], seq(from = 1, to = 100, by = 5))
`

The first element of this list is a character array of letters from a to j
The second element of this list is a numeric vector that includes integers from 1 to 100, skipping by 5 (1, 6, 11, 16 etc). 

We refer to the element of a list using double square brackets [[ ]]. Within each element we can search for the member elements by using single square brackets [], unless it is also a list. 

`
myList[[1]]
`
Produces the first element, which is a vector of letters a to j. 

`myList[[2]][3]`
produces the third element of the second element of the list, which is 11. 


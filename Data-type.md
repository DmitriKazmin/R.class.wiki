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

Vectors are one-dimensional arrays of data, which can have anywhere from 2 to a (theoreticallY) infinite number of values stored in it. To create a vector we use the c() function: 

` myVector <- c(1, 2, 3, 4, 5)` 
` myOtherVector <- c("My", "Name", "is", "Dmtiri") `

In the examples above we have created a vector of a class "integer" and a vector of a class "character". 

Importantly, you cannot mix the values of different classes in the same vector in R. If you are creating a logical vector, you cannot add anything but TRUE or FALSE values to it. If you are creating a numeric vector, every element must be a real number. 

### Matrices


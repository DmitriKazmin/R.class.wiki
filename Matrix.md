Matrices are a type of variables used in R. They are two-dimensional arrays of numbers (numeric matrices) or logicals (TRUE or FALSE) (logical matrices). 

The easiest way to construct a matrix is to use a command like this: 

`# Let's create a matrix and fill it with random numbers sampled from a uniform distribution`

`mat.1 <- matrix(ncol = 5, nrow = 10, c(sample(1:100, 50)))`

We can give the rows and columns of a matrix their names

`dimnames(mat.1) <- list(c(letters[1:10]), 
                        c("John", "Mary", "NoName", "DeleteTableStudents", "Opossum"))`

And see what are the names of the rows and columns

`row.names(mat.1)`

`colnames(mat.1)`

We can also replace any name with something else

`colnames(mat.1)[4] <- "DoNotDelete"`


We can get the dimensions of the matrix

`dim(mat.1)  `

will produce the numbers 10 and 5. First dimension is always rows, the second is columns. 

We can refer to any member of the matrix by it's index, or "coordinates". 
Indices are enclosed in square brackets. 
Vertical coordinate goes first, the horizontal coordinate goes second. 
Indexing starts with 1, not with 0 as in Python
Indices are separated by a comma
If we want to get the entire row of column of a matrix, we replace the corresponding index with an empty space (or no space)
`mat.1[1,1]`

`mat.1[5,5]`

`mat.1[, 3]`

`mat.1[5, ]`


To get the last column, we can use: 

`mat.1[, ncol(mat.1)]`

Or the previous to last row: 


`mat.1[nrow(mat.1) - 1, ]`


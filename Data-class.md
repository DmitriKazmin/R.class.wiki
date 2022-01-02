Data stored in variables in R can belong to different classes. This is important, because we can perform certain operations on data of certain classes, but not other classes. For instance, we can perform mathematical operations on data of numeric or integer class, but we cannot do this for data of character class. 

There are the following classes of data in R: 

* numeric (e.g. 2.5, pi)
* integer (e.g. 2, 10)
* complex (e.g. 1 + 2i)
* character (e.g. "Dmitri Kazmin")
* logical (TRUE or FALSE)

To find out the class of the data stored in a variable we use the class() function. 

There is also a special data class in R called "factor". The data of all classes above can be represented as factors by using as.factor() or factor() functions. Using these functions on a variable or a sequence of values tells R that a variable is nominal. The factor stores the nominal values as a vector of integers in the range [ 1... k ] (where k is the number of unique values in the nominal variable), and an internal vector of character strings (the original values) mapped to these integers. Factors are useful when running statistical modeling methods such as ANOVA, generalized linear models, or for plotting. 

Some variable types can store only the data of the same class. For instance, [vectors](https://github.com/DmitriKazmin/R.class/wiki/Vectors) can store the data of any of the five classes above, but you cannot mix the data of different classes in the same vector. For instance, if you create a vector: 

` myVector <- c("a", "b", "c", 50)`

R will convert the numeral 50 to a string, to match the class of the other three elements. To convert it back to a number, you will have to use the as.numeric() function: 

`as.numeric(myVector[4]) # will give you a numeric value 50  `

Other data types, such as [data frames](https://github.com/DmitriKazmin/R.class/wiki/Data-frames), can store the data of any class. In the case of data frames, however, each column must have the data of the same class. You can have a column of logicals, a column of character strings, a column of integers and a column of complex numbers, but you cannot mix integers and complex numbers in the same column, for example. 


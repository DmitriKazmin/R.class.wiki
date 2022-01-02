Data frames are two-dimensional structures that can hold both character, numeric and logical values

Let's create an empty 4x6 data frame called "df": 

`df <- data.frame("Name" = factor(4), 
                 "Age.years" = integer(4), 
                 "Weight.lb" = numeric(4), 
                 "Height.cm" = numeric(4), 
                 "Grade" = character(4), 
                 "Blonde" = logical(4))`

And fill it with values. 
To refer to the columns of a data frame, we use the dollar sign $

`df$Name <- c("Mary", "John", "Agnes", "Bob")`

`df$Age.years <- c(17, 16, 19, 18)`

`df$Weight.lb <- c(115, 180, 135, 163)`

`df$Height.cm <- c(150, 182, 165, 190)`

`df$Grade <- c("A", "A", "B", "C")`

`df$Blonde <- c(TRUE, TRUE, FALSE, FALSE)`


We can give rows names, just like with matrices

`row.names(df) <- paste("Student.", c(1:4), sep = "")`

We can always add more columns to the data frame

`df$Eye.color <- c("Green", "Brown", "Grey", "Red")`

### Subsetting a data frame

`girls <- subset(df, Name == "Mary" | Name ==  "Agnes")`  

== is a logical operator "EQUALS TO". Do not confuse it with a mathematical operator "equals". 

| is a [boolean](https://en.wikipedia.org/wiki/Boolean_data_type) operator "OR". 

`heavy <- subset(df, Weight.lb > 150)`

`vampires <- subset(df, Eye.color == "Red")`

### Ordering a data frame
`df <- df[order(df$Age.years), ]`

In this example we have ordered the rows of a data frame df by the values in the "Age.years" column, in the descending order. 

###  Deleting data from a data frame

`df.1 <- df[, -6]`

`df.2 <- df[!(df$Blonde == "TRUE"), ]  `

! sign stands for "not"  (also a boolean)
Lists are linear structures that can contain characters, numbers, vectors, logicals, matrices, data frames or other lists

Initialize an empty list: 

`l1 <- list()`

Initialize a pre-filled list

`l2 <- list(letters[1:10], seq(from = 1, to = 100, by = 5))`

### Indexing a list

To refer to a member of a list, we use double square brackets [[ ]]

`l2[[2]]` 

will produce a sequence of numbers from 1 to 100, skipping by  5

`l2[[1]][3:5]`

will produce letters c, d, e

### Adding data to an empty list

`l1 <- list(l2, mat.1, df, c("TRUE", "TRUE", "FALSE"), c("Dmitri", "Kazmin"), c(1:10)) `

### Addressing the members of a list

In the above example, investigate the contents of the list: 

`l1[[1]][[1]][3] `

This should be "c"

`l1[[2]][2,3]`

This should be whatever random number, because these numbers were randomly sampled. 

`l1[[3]]$Name` 

This should produce the names of four students

`l1[[4]]`  

This should produce a logical vector

`paste(l1[[5]][1], l1[[5]][2], sep = " ")`

This should produce "Dmitri Kazmin"

`l1[[6]][11]` 

This should produce out-of-bounds error or an NA value
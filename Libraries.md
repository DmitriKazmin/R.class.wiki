R is a community project. Base R provides a wide variety of built-in functionalities; however many people and research groups choose to create new functions to perform more specialized tasks, not available in base R. A collection of custom-made functions is called a library. Sometimes it is also referred to as "package". 

[CRAN](https://cran.r-project.org) maintains the main repository of available R libraries. 

You can see your available libraries in R studio (by default in the lower right panel, under the "Packages" tab). If you don't find the library you need, you can install it either directly from R Studio by clicking the "install" button, or, alternatively, using the [bioconductor](https://www.bioconductor.org) from the command line. 

To activate (load) a library and all of its functions, you can click on the checkbox in the "Packages" pane. However, it is a much better practice to load all of the libraries used in your code from the beginning, before all other lines: 

`library(ggplot2)`

will load the ggplot2 library, used for making custom plots and charts. Once the library is loaded, the checkmark next to its name will automatically light up, so you can always see which libraries you have active. 

You can get a help on any library by clicking on its name. This will open the Help pane, which can be navigated just like a web browser. 
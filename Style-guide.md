# Guide to code and naming conventions

## Code

+ Variable names should use lower case whenever possible and snake case for multiple-word variable names
    + good: `obs`, `plant_names`
    + bad: `Obs`, `plant.names`
+ Variable names should be descriptive
    + good: `plant_names`
    + bad: `x`, `df`
+ The assignment operator should be used for variable assignment
    + good: `<-`
    + bad: `=`
+ When possible, lines should not be longer than 80 characters
+ Custom functions should be documented using roxygen2 comments, including, at least, `@param`, `@details`, and `@return` tags
    + See [Chapter 10](https://r-pkgs.org/man.html) of R Packages book, especially sections [10.3 Roxygen comments](https://r-pkgs.org/man.html#roxygen-comments) and [10.4 Documenting functions](https://r-pkgs.org/man.html#man-functions)

## File names
+ File names should use dashes to separate words (with one caveat, below)
    + good: count-gbif-occurrences.R
    + bad: count gbif occurrences.R
+ File names including Latin binomial should use an underscore to separate genus from specific epithet
    + good: papilio_multicaudata-ggplot.R
    + bad: papilio-multicaudata-ggplot.R
# Data Cleaning

### Data gathered by hand

Data gathered by humans and entered into a spreadsheet by humans is usually messy. The differences, especially in text, that a human considers insignificant, often cause problems when processing the data programmatically.

The most obvious examples would be capitalisation, spaces, underscores and hyphens.

Date of scan,
date of scan,
date_of scan,
date_of_scan,
date-of-scan and 
date  of scan

would all seem to be the same to a human reader. This type of variation makes automated processes much more difficult.

The aim of any data cleaning is to put the data into a format that is known as 'clean' data, as much as possible.
An excellent brief text on this subject is [Jeff Leek "Data Style"](http://leanpub.com/datastyle) and a text linked in that book [Hadley Wickham's paper](http://vita.had.co.nz/papers/tidy-data.pdf)

### The features of clean data are:

- Each variable you measure should be in one column
- Each different observation of that variable should be in a different row
- There should be one table for each “kind” of variable
- If you have multiple tables, they should include a column in the table that allows them to be linked


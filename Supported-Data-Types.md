Currently the grid supports seven different types of 'data' for the grid columns:
- string
- number
- date
- time
- datetime
- boolean
- custom

The data type can be specified for each column in the [grid configuration object](https://github.com/mosbymc/HTML-Data-Grid-Widget/wiki/Grid-Configuration) passed to the 'createGrid' function during initialization via the 'type' property. If no 'type' is specified, the data for that column is treated as a string.

Data types control how several different grid functionalities work, especially when using client-side paging through the grid; you'll want to make sure that you set the data type for all non-string columns to ensure proper functioning. Below are the grid functionalities that make use the data type.

#### Client-side-only functionalities ####
- Sorting
- Filtering
- Advanced Filtering
- Aggregates
- Grouping
- Group Aggregates

#### Client-side and Server-side functionalities ####
- Editing
- Formatting


### Custom Data Types ###
Custom data types are a way to 'inject' you own html or text into a column. Essentially every row in the grid will have the same inner content for each 'custom' column. This is useful for functionalities like allowing a user to click the grid cell to re-run a report for a specific row's data. Eventually I'd like to allow custom type columns to provide a function to be called for each row so the grid's consumer can determine exactly what to put in each cell of that columns. But for now a custom type column must either have a .html or a .text property to display anything in the cells; which means it is a static definition of what to put in every cell of that column.
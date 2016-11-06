The grid supports formatting for several column formats. When a format is provided for a column, all data displayed in the grid for that column will be formatted accordingly. To provide a format for a column, add a .format property to the column object. Listed below are the column data types that support a format and how to construct a proper format.

**NOTE:** Currently the grid does not support localization, but that is something I hope to implement. For now, all thousand-separators are commas, all decimal characters are periods, and it will use the dollar symbol ($) for currency

# Number
All number formats will round the decimals to the nearest decimal place specified in the format
### Standard Number Formats 
1. n - Formats the number with comma-separated thousands and decimals
 - 'n' - 12345.678 = 12,345.68
 - 'n0' - 12345.678 = 12,346
 - 'n4' - 12345.678 = 12,345.6780

2. c - Formats the number with comma-separated thousands, decimals, and prepends a dollar symbol ($)
 - 'c' - 12345.678 = $12,345.67
 - 'c0' - 12345.678 = $12,346
 - 'c3' - 12345.678 = $12,345.678

3. p - Formats the number as a percentage; the number is multiplied by 100
 - 'p' - 1.0267 = 102.67%
 - 'p0' - 1.0267 = 103%
 - 'p3' - 1.0267 = 102.700%

### Custom Number Formats
Custom number formats are created by specifying one or more of the following:

1. 0 - Will replace the '0' in the format with the corresponding digit in the number if one exists, otherwise a zero is placed in that digit's location
 - '000' - 12345.678 = 12345
 - '000000 - 123.867 = 000123

2. \#\ - Will replace the '#' in the format with the corresponding digit in the number if one exists, otherwise no digit appears in the formatted number in that digit's location
 - '###' - 12345.678 = 12345
 - '######' - 123.867 = 123

3. . - Will determine the location of the decimal separator in the formatted number
 - '000.000' - 12345.678 = 12345.678

4. , - Will insert commas separators between each group of three digits
 - '00,000.##' - 12345.678 = 12,345.68


# Date
### Custom Date Formats
**NOTE:** The custom date formats that the grid currently supports, must have two characters for the day and month, and four characters for the year. More date formatting support to come.

1. 'mm/dd/yyyy' - Oct. 10, 1982 = 10/18/1982
2. 'dd/mm/yyyy' - Oct. 10, 1982 = 18/10/1982
3. 'yyyy/mm/dd' - Oct. 10, 1982 = 1982/10/18




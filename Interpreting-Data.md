Note: The data format is somewhat similar to the Carrier Infinity data:  See: https://github.com/nebulous/infinitude/wiki/Infinity---interpreting-data


The first three bytes of the data refer to a "register" which represents a table and row number. The high byte of the register relates to a table, and the low byte refers to a row in that table. 

Some example data (checksums omitted):

    9 0   1 0   4    0 0 12  0 9 5 128        // Master Zone 1 writing to CZII Controller Table 9, Row 1 the value "128"
    1 0   9 0   1    0 0 6   0 

    2 0   1 0   3    0.0.11  0 2 3 
    1 0   2 0   13   0.0.6   0 2 3 1 0 0 0 4 69 68 66 78 0



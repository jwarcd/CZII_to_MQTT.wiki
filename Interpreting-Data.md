Note: The data format is somewhat similar, but a very simplified version of the Carrier Infinity data format.  See: https://github.com/nebulous/infinitude/wiki/Infinity---interpreting-data

The first three bytes of the data refer to a "register" which represents a table and row number. The high byte of the register relates to a table, and the low byte refers to a row in that table. 

Some example data (checksums omitted):

    // Zone 1 Master writing to CZII Controller Table 9, Row 5 the value "128"
    9 0   1 0   4    0 0 12  0 9 5 128
    // Ack response "0" from CZII Controller to Zone 1 Master 
    1 0   9 0   1    0 0 6   0  

    // Request from Zone 1 Master to Zone 2 for Table 2, Row 3 data
    2 0   1 0   3    0 0 11  0 2 3            
    // Response from Zone 2 to Zone 1 Master with data "1 0 0 0 4 69 68 66 78 0" 
    1 0   2 0   13   0 0 6   0 2 3 1 0 0 0 4 69 68 66 78 0

## Table 9

###Row 1

###Row 2

###Row 3

###Row 4

###Row 5

##Table 2

###Row 1

###Row 2

###Row 3


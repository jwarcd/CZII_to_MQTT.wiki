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

##Table 1

###Row 1

    1.0  3.0  3   0.0.11  0.1.1  225.120.
    3.0  1.0  19  0.0.6   0.1.1.0.240.0.207.0.240.0.240.0.240.0.240.0.240.0.240.  22.253


###Row 2

    1.0  3.0  3   0.0.11  0.1.2.  161.121
    3.0  1.0  17  0.0.6   0.1.2.6.2.0.79.3.10.0.1.2.2.243.100.1.160.  98.32

###Row 3
    
    1.0  3.0  3   0.0.11  0.1.3.  96.185
    3.0  1.0  19  0.0.6   0.1.3.0.7.0.0.0.0.0.0.0.0.0.0.0.0.0.0.  162.191

###Row 4
    
    1.0  3.0  3   0.0.11  0.1.4.  33.123
    3.0  1.0  10  0.0.6   0.1.4.0.0.0.0.0.0.0.  41.53

###Row 5

    1.0  3.0  3   0.0.11  0.1.5.  224.187
    3.0  1.0  8   0.0.6   0.1.5.0.0.0.0.0.  154.218

###Row 6

    1.0  3.0  3   0.0.11  0.1.6.  160.186
    3.0  1.0  16  0.0.6   0.1.6.0.0.4.98.61.0.0.0.0.0.0.10.6.  239.112

###Row 7

    1.0  3.0  3   0.0.11  0.1.7.  97.122
    3.0  1.0  18  0.0.6   0.1.7.0.0.35.0.0.0.0.0.12.12.12.12.12.12.0.  31.22

###Row 8

    1.0  3.0  3   0.0.11  0.1.8.  33.126
    3.0  1.0  19  0.0.6   0.1.8.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.  146.143

###Row 9
    1.0  3.0  3   0.0.11  0.1.9.  224.190
    3.0  1.0  18  0.0.6   0.1.9.184.61.2.35.45.3.153.0.29.2.60.128.240.0.0.  238.25

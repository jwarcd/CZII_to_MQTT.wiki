Note: The data format is somewhat similar, but a very simplified version of the Carrier Infinity data format.  See: https://github.com/nebulous/infinitude/wiki/Infinity---interpreting-data

The first three bytes of the data refer to a "register" which represents a table and row number. The high byte of the register relates to a table, and the low byte refers to a row in that table. A dot "." is used as a delimiter between bytes.

Zone 1 is the master controller in a CZII system.

Some example data (checksums omitted):

    // Zone 1 Master writing to CZII Controller Table 9, Row 5 the value "128"
    9.0   1.0   4    0.0.12  0.9.5.128
    // Ack response "0" from CZII Controller to Zone 1 
    1.0   9.0   1    0.0.6   0  

    // Request from Zone 1 to Zone 2 for Table 2, Row 3 data
    2.0   1.0   3    0.0.11  0.2.3            
    // Response from Zone 2 to Zone 1 with data "1 0 0 0 4 69 68 66 78 0" 
    1.0   2.0   13   0.0.6   0.2.3.1.0.0.0.4.69.68.66.78.0

## Table 9

###Row 1

    9.0  1.0  3   0.0.11  0.9.1.                                              213.184
    1.0  9.0  11  0.0.6   0.9.1.255.255.255.255.255.255.255.255.              52.154

###Row 2

    9.0  1.0  3   0.0.11  0.9.2.                                              149.185
    1.0  9.0  11  0.0.6   0.9.2.255.255.255.255.255.255.255.255.              32.106

###Row 3

    9.0  1.0  3   0.0.11  0.9.3.                                              84.121
    1.0  9.0  10  0.0.6   0.9.3.195.3.136.71.255.0.0.                         158.201

Bytes 0,1 and 2: Table & Row

Byte 3 : Unknown

Bytes 4 and 5: Outside Temperature
The bytes (3.136) represent the outside temperature.  To get deg F convert the two bytes (2s compliment format) into decimal and divide by 16.

Bytes 6: Leaving Air Temperature???

Bytes 7-9: Unknown

###Row 4

    9.0  1.0  11  0.0.12  0.9.4.15.0.0.0.0.0.0.0.                             119.181
    1.0  9.0  1   0.0.6   0.                                                  170.240

Bytes 0,1 and 2: Table & Row

Bytes 3-10: Damper positions for Zones 1-8.  Value is from 0 (fully closed) to 15 (fully open).

###Row 5

    9.0  1.0  4   0.0.12  0.9.5.128.                                          142.217
    1.0  9.0  1   0.0.6   0.                                                  170.240

Zone 1 write to Zone 9 configuration info:

Bytes 0,1 and 2: Table & Row

Byte 3 : Bit mask of furnace state?

    Fan Off             (128) (80) (1000 0000)
    Fan On              (160) (A0) (1010 0000)
    Fan On, Heat On     (161) (A1) (1010 0001)

<table>  
  <tr>
    <th colspan="8">Byte 3</th>
  </tr>
  <tr>
    <th>DeHumidify</th>
    <th>Humidify</th>
    <th>Fan State (G)</th>
    <th>Reversing Valve</th>
    <th>Aux Heat Stage 2 (W2)</th>
    <th>Aux Heat Stage 1 (W1)</th>
    <th>Compressor Stage 2 (Y2)</th>
    <th>Compressor Stage 1 (Y1)</th>
  </tr>
  <tr>
    <td>1 bit</td>
    <td>1 bit</td>
    <td>1 bit</td>
    <td>1 bit</td>
    <td>1 bit</td>
    <td>1 bit</td>
    <td>1 bit</td>
    <td>1 bit</td>
  </tr>
</table>

##Table 2

###Row 1

    2.0  1.0  13  0.0.12  0.2.1.0.60.3.140.3.0.0.0.2.0.                       118.53

Zone 1 sends to Zone 2 status info:

Bytes 0,1 and 2: Table & Row

Byte 3 : Unknown

Byte 4: Humidity

Bytes 5 and 6:  Outside Temperature
The bytes (3.140) represent the outside temperature.  To get deg F convert the two bytes (2s compliment format) into decimal and divide by 16.

Byte 7-12 : Unknown

###Row 2

    2.0  1.0  10  0.0.12  0.2.2.0.0.0.0.67.77.0.                              9.79

Zone 1 sends data to Zone 2:

Bytes 0,1 and 2: Table & Row

Byte 3-6 : Unknown

Byte 7: Zone Heat set point (deg F)

Byte 8: Zone Cool set point (deg F)

Byte 9 : Unknown

###Row 3

    2.0  1.0  3   0.0.11  0.2.3.                                              118.109
    1.0  2.0  13  0.0.6   0.2.3.0.0.0.0.4.120.71.67.77.0.                     124.193

Zone 2 responds to Zone 1 with status info:

Bytes 0,1 and 2: Table & Row

Byte 3-6 : Unknown

Bytes 7 and 8: Zone Temp?  The bytes (4.120) represent the outside temperature. To get deg F convert the two bytes (2s compliment format) into decimal and divide by 16.

Byte 9: Zone Temperature (deg F)

Byte 10: Zone Heat set point (deg F)

Byte 12: Zone Cool set point (deg F)

##Table 1

Table 1 messages are not normally transmitted on the CZII communication bus during normal use, but if a request is sent to Zone 1 it will respond with data for rows 1-34.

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

Zone 1 sends to Zone 3 data:

Bytes 0,1 and 2: Table & Row

Byte 3-4 : Unknown

Bytes 5 and 6:  Zone 1 Temperature
The bytes (4.98) represent the outside temperature.  To get deg F convert the two bytes (2s compliment format) into decimal and divide by 16.

Byte 7 : Zone 1 Humidity

Byte 7-13 : Unknown

Byte 14-15 : Seems to be a time value. High byte is Minutes, low byte is seconds. 

###Row 7

    1.0  3.0  3   0.0.11  0.1.7.  97.122
    3.0  1.0  18  0.0.6   0.1.7.0.0.35.0.0.0.0.0.12.12.12.12.12.12.0.  31.22

###Row 8

    1.0  3.0  3   0.0.11  0.1.8.  33.126
    3.0  1.0  19  0.0.6   0.1.8.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.  146.143

###Row 9
    1.0  3.0  3   0.0.11  0.1.9.  224.190
    3.0  1.0  18  0.0.6   0.1.9.184.61.2.35.45.3.153.0.29.2.60.128.240.0.0.  238.25

###Row 10
    1.0  8.0  3   0.0.11  0.1.10.                                             211.143
    8.0  1.0  19  0.0.6   0.1.10.0.240.0.207.0.0.0.0.0.0.0.0.0.0.0.0.         40.53

###Row 11
    1.0  8.0  3   0.0.11  0.1.11.                                             18.79
    8.0  1.0  19  0.0.6   0.1.11.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.             156.239

###Row 12
    1.0  8.0  3   0.0.11  0.1.12.                                             83.141
    8.0  1.0  17  0.0.6   0.1.12.1.0.0.0.0.0.0.0.0.0.0.0.0.0.                 72.75

###Row 13
    1.0  8.0  3   0.0.11  0.1.13.                                             146.77
    8.0  1.0  11  0.0.6   0.1.13.0.0.0.0.0.0.0.0.                             249.171

###Row 14
    1.0  8.0  3   0.0.11  0.1.14.                                             210.76
    8.0  1.0  11  0.0.6   0.1.14.2.3.0.0.0.0.0.0.                             95.130

###Row 15
    1.0  8.0  3   0.0.11  0.1.15.                                             19.140
    8.0  1.0  19  0.0.6   0.1.15.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.             222.46

###Row 16
    1.0  8.0  3   0.0.11  0.1.16.                                             82.68
    8.0  1.0  19  0.0.6   0.1.16.82.77.76.76.76.76.76.76.67.67.68.68.68.68.68.68.  7.26

Bytes 0,1 and 2: Table & Row

Byte 3 : Current cool setpoint

Byte 11 : Current heat setpoint

###Row 17
    1.0  8.0  3   0.0.11  0.1.17.                                             147.132
    8.0  1.0  19  0.0.6   0.1.17.184.3.4.3.1.3.3.2.150.0.0.0.0.0.0.240.       20.22

###Row 18
    1.0  8.0  3   0.0.11  0.1.18.                                             211.133
    8.0  1.0  7   0.0.6   0.1.18.3.22.33.47.                                  145.7

Bytes 0,1 and 2: Table & Row

Byte 3 : Day of Week: Sun=0, Mon=1, Tue=2, Wed=3, Thur=4, Fri=5, Sat=6

Byte 4,5,6 : Hour, Minute, Seconds


###Row 19
    1.0  8.0  3   0.0.11  0.1.19.                                             18.69
    8.0  1.0  19  0.0.6   0.1.19.0.0.0.0.0.0.0.0.0.0.0.0.0.22.0.0.            247.44

###Row 20
    1.0  8.0  3   0.0.11  0.1.20.                                             83.135
    8.0  1.0  11  0.0.6   0.1.20.0.0.0.0.0.0.0.0.                             94.59

###Row 21
    1.0  8.0  3   0.0.11  0.1.21.                                             146.71
    8.0  1.0  19  0.0.6   0.1.21.255.243.255.238.0.0.0.0.0.0.0.0.0.0.0.0.     208.172

###Row 22
    1.0  8.0  3   0.0.11  0.1.22.                                             210.70
    8.0  1.0  19  0.0.6   0.1.22.4.64.4.66.0.0.0.0.0.0.0.0.0.0.0.0.           187.12

###Row 23
    1.0  8.0  3   0.0.11  0.1.23.                                             19.134
    8.0  1.0  11  0.0.6   0.1.23.255.255.255.255.255.255.255.255.             11.79

###Row 24
    1.0  8.0  3   0.0.11  0.1.24.                                             83.130
    8.0  1.0  13  0.0.6   0.1.24.67.68.0.0.0.0.0.0.3.149.                     148.5

###Row 25
    1.0  8.0  3   0.0.11  0.1.25.                                             146.66
    8.0  1.0  5   0.0.6   0.1.25.3.141.                                       52.44

###Row 26
    1.0  8.0  3   0.0.11  0.1.26.                                             210.67
    8.0  1.0  19  0.0.6   0.1.26.4.48.4.48.0.0.0.0.0.0.0.0.0.0.0.0.           182.89

###Row 27
    1.0  8.0  3   0.0.11  0.1.27.                                             19.131
    8.0  1.0  19  0.0.6   0.1.27.4.64.255.246.0.0.0.0.0.0.0.0.0.0.0.0.        101.17

###Row 28
    1.0  8.0  3   0.0.11  0.1.28.                                             82.65
    8.0  1.0  19  0.0.6   0.1.28.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.             35.27

###Row 29
    1.0  8.0  3   0.0.11  0.1.29.                                             147.129
    8.0  1.0  19  0.0.6   0.1.29.4.48.4.48.0.0.0.0.0.0.0.0.0.0.0.0.           4.104

###Row 30
    1.0  8.0  3   0.0.11  0.1.30.                                             211.128
    8.0  1.0  19  0.0.6   0.1.30.5.32.4.208.0.0.0.0.0.0.0.0.0.0.0.0.          91.101

###Row 31
    1.0  8.0  3   0.0.11  0.1.31.                                             18.64
    8.0  1.0  8   0.0.6   0.1.31.0.0.0.0.120.                                 223.245

###Row 32
    1.0  8.0  3   0.0.11  0.1.32.                                             82.80
    8.0  1.0  7   0.0.6   0.1.32.128.0.0.128.                                 56.175

###Row 33
    1.0  8.0  3   0.0.11  0.1.33.                                             147.144
    8.0  1.0  7   0.0.6   0.1.33.0.3.141.61.                                  121.142

###Row 34
    1.0  8.0  3   0.0.11  0.1.34.                                             211.145
    8.0  1.0  5   0.0.6   0.1.34.55.120.                                      147.102


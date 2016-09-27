Home

This method detects if the current buffer has a valid data frame.  If none is found the data is shifted
  and we return false.

  Carrier Comfort Zone || (CZII) data frame structure:
  Similar to the Carrier Infinity protocol, see: https://github.com/nebulous/infinitude/wiki/Infinity-serial-protocol

   |-----------------------------------------------------------------------------------|
   |                                       Frame                                       |
   |-----------------------------------------------------------------------------------|
   |                      Header                          |           |                |
   |-------------------------------------------------------           |                |
   | 2 bytes | 2 bytes | 1 byte |  2 bytes  | 1 byte      |   Data    |   Checksum     |
   |-----------------------------------------------------------------------------------|
   | Dest    | Source  | Data   | Reserved  | Function    |  0-255    |    2 bytes     |
   | Address | Address | Length |           |             |  bytes    |                |
   |-----------------------------------------------------------------------------------|

    Example Data: 9 0   1 0   3   0 0 11   0 9 1   213 184
		Destination	= 9
		Source 		= 1
		Data Length = 3
		Function 	= 11 (Read Request)
		Data 		= 0 9 1
		Checksum 	= 213 184

   CZII Function Codes:
		6 (0x06) Response
			 1 Byte Length, Data=0x00 – Seems to be an ACK to a write
			 Variable Length > 3 bytes – a response to a read request
		11 (0x0B) Read Request
			 3 byte Length, Data=register of data to get
		12 (0x0C) Write Request
			 Variable Length > 3 bytes
			 First 3 bytes of data are register to write
			 Following bytes are data to write
		21 (0x15) Error?
			 1 Byte Length, Data=0x0A
			 Not sure of this – think it is an error response




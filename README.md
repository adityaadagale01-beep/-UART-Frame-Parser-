Name: Aditya Adagale

This is my solution for the Embed Square embedded C assignment.

## Modules

uart_parser- UART frame parser. It reads one byte at a time with a state machine, checks the XOR checksum, and drops a half-received frame if the next byte comes too late . It has its own main() with the test cases.

## Frame format

SOF   CMD   LEN   PAYLOAD   CHECKSUM
0xAA  1B    1B    LEN bytes 1B

LEN can be 0 to 16. CHECKSUM is the XOR of CMD, LEN and all payload bytes.

parser_feed() returns:

1  full valid frame
0  still receiving
-1 checksum error
-2 timeout
-3 length is more than 16

The timeout is checked first, before the new byte is used. If the timeout is 0 , it is turned off. I did not use sleep (), the time is just passed in as a number.

## Tests in main()

1. Clean valid frame
1b. Same frame with checksum 0x22, which is rejected
2. Timeout in the middle of a frame, then a good frame after it
3. Two good frames one after another
4. Same data as test 2 but with timeout off, so the old frame is never dropped and the good frame is lost

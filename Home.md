## Overview
A simple Java socket calculator program.

- Server: Handles arithmetic requests (+, -, *, /)
- Client: Sends expressions and displays results
- Protocol: ASCII text lines (`<number> <operator> <number>`)

## Architecture
- Multi-threaded server using `Thread` class
- Each client handled independently
- Communication via TCP sockets (port 9999)

## Configuration
- `server_info.dat` used to store host and port
- Default: localhost:9999

## How to Run
1. Run `CalcServer.java` (you must run 'CalServer.java' first!!)
2. Run `CalClient.java`
3. Input examples:
    ex) 10 + 20
        30 / 5



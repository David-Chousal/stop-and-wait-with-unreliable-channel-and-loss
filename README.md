# TFv3 - Reliable Data Transfer Protocol (rdt3.0)

This project implements **TFv3**, a reliable file transfer protocol based on **rdt3.0** (Reliable Data Transfer 3.0) from the textbook. The protocol uses UDP to transfer files from a client to a server with error detection, loss handling, and retransmission mechanisms.

## Overview

TFv3 implements a unidirectional file transfer protocol where:
- **Client** sends data packets to the server
- **Server** receives data packets and sends ACK (acknowledgment) messages back
- Communication uses **sequence numbers** (0 and 1) for reliable delivery
- **Checksums** are used to detect corrupted packets
- **Timeout and retransmission** handle lost packets and ACKs

## Features

### Protocol Features
- **Sequence Numbers**: Alternates between 0 and 1 for each packet
- **Checksum Validation**: XOR-based checksum to detect packet corruption
- **Timeout Mechanism**: Uses `select()` with 1-second timeout for retransmission
- **Retry Logic**: Maximum of 3 retries per packet before giving up

### Error Simulation
The protocol includes simulation of real-world network conditions:
- **Packet Loss**: 20% probability that data packets are dropped
- **ACK Loss**: 20% probability that ACK messages are dropped
- **Checksum Corruption**: 20% probability that checksums are corrupted (set to 0)

## Files

- `c3Template.c` - UDP Client program
- `s3Template.c` - UDP Server program

## Compilation

Compile both programs using GCC:

```bash
gcc -o client c3Template.c
gcc -o server s3Template.c
```

Or compile with additional flags for debugging:

```bash
gcc -Wall -g -o client c3Template.c
gcc -Wall -g -o server s3Template.c
```

## Usage

### Running the Server

Start the server first. The server will wait for incoming connections:

```bash
./server <port> <dstfile>
```

**Parameters:**
- `<port>` - Port number to listen on (e.g., 8080)
- `<dstfile>` - Destination file path where received data will be written

**Example:**
```bash
./server 8080 received_file.txt
```

### Running the Client

Once the server is running, start the client:

```bash
./client <ip> <port> <srcfile>
```

**Parameters:**
- `<ip>` - Server IP address (e.g., 127.0.0.1 for localhost)
- `<port>` - Server port number (must match server's port)
- `<srcfile>` - Source file path to send

**Example:**
```bash
./client 127.0.0.1 8080 file_to_send.txt
```

### Complete Example

**Terminal 1 (Server):**
```bash
./server 8080 output.txt
```

**Terminal 2 (Client):**
```bash
./client 127.0.0.1 8080 input.txt
```

## Protocol Details

### Client Behavior (Sender)

1. **Packet Preparation**:
   - Reads data from file in 10-byte chunks
   - Assigns sequence number (0 or 1)
   - Calculates checksum
   - Randomly corrupts checksum (20% chance) or drops packet (20% chance)

2. **Transmission**:
   - Sends packet to server
   - Starts 1-second timer using `select()`

3. **ACK Processing**:
   - If timeout: retransmits packet and increments retry counter
   - If ACK received: validates checksum and sequence number
   - If valid ACK: moves to next packet
   - If invalid ACK: retransmits packet

4. **Termination**:
   - Sends zero-length packet to signal end of transmission

### Server Behavior (Receiver)

1. **Packet Reception**:
   - Receives packets from client
   - Validates checksum
   - Validates sequence number

2. **ACK Sending**:
   - If packet is valid: sends ACK with correct sequence number
   - If packet is corrupted or wrong sequence: resends previous ACK
   - Randomly corrupts ACK checksum (20% chance) or drops ACK (20% chance)

3. **Data Writing**:
   - Writes valid packet data to destination file
   - Alternates expected sequence number between 0 and 1

## Protocol Flow (rdt3.0)

```
Client                                    Server
  |                                         |
  |---[Packet 0, Data]-------------------->|
  |                    [ACK 0]             |
  |<---------------------------------------|
  |                                         |
  |---[Packet 1, Data]-------------------->|
  |                    [ACK 1]             |
  |<---------------------------------------|
  |                                         |
  |---[Packet 0, Data]-------------------->| (if lost/corrupted)
  |                    [Timeout]           |
  |---[Packet 0, Data]-------------------->| (retransmit)
  |                    [ACK 0]             |
  |<---------------------------------------|
  |                                         |
  |---[Packet 0, len=0]------------------->| (end of file)
  |                    [ACK 0]             |
  |<---------------------------------------|
```

## Error Handling

### Packet Loss
- Client detects timeout (1 second)
- Client retransmits the packet
- Maximum 3 retries before giving up

### ACK Loss
- Server randomly drops ACKs (20% probability)
- Client times out and retransmits packet
- Server receives duplicate packet and resends ACK

### Checksum Corruption
- Both client and server can corrupt checksums (20% probability)
- Receiver detects corruption and requests retransmission
- Sender retransmits packet

### Sequence Number Errors
- Receiver validates sequence number
- If wrong sequence: sends duplicate ACK
- Sender retransmits packet

## Testing

To test the protocol, you can:

1. **Create a test file:**
   ```bash
   echo "Hello, this is a test file for TFv3 protocol!" > test.txt
   ```

2. **Run server:**
   ```bash
   ./server 8080 received.txt
   ```

3. **Run client:**
   ```bash
   ./client 127.0.0.1 8080 test.txt
   ```

4. **Verify the received file:**
   ```bash
   diff test.txt received.txt
   ```

## Output Messages

### Client Output
- `Client sending packet` - Packet being sent
- `Dropping packet` - Packet loss simulation
- `Client: Corrupting checksum` - Checksum corruption simulation
- `Timeout` - No ACK received within 1 second
- `Client received ACK X, checksum Y` - ACK received
- `Client: Bad checksum` - Corrupted ACK detected
- `Client: Bad seqnum` - Wrong sequence number
- `Client: Good ACK` - Valid ACK received

### Server Output
- `Waiting for packets to come.....` - Server ready
- `Packet{ header: { seq_ack: X, len: Y, cksum: Z }, data: "..." }` - Packet received
- `Server: Bad checksum` - Corrupted packet detected
- `Server: Bad seqnum` - Wrong sequence number
- `Server: Good packet` - Valid packet received
- `Server sending ACK X, checksum Y` - ACK being sent
- `Dropping ACK` - ACK loss simulation
- `Server: Corrupting ACK checksum` - ACK checksum corruption

## Notes

- The protocol uses **alternating-bit protocol** (sequence numbers 0 and 1)
- Packet size is limited to 10 bytes of data
- Timeout is set to 1 second
- Maximum retries per packet is 3
- Random number generator is seeded with current time for different simulation patterns each run

## Requirements

- Linux/Unix environment (macOS, Linux)
- GCC compiler
- Standard C libraries (stdio, stdlib, string, unistd, sys/socket, etc.)

## Author

David Chousal  
Date: 11/04/2025  
Course: CSEN146 - Lab6


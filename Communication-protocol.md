# Message structure
A packet is composed of a Header and a Body, both sent seperatly.

## Header
The Header of the packet is composed of 3 fields encoded on 4 bytes (32bits):
```
[--------][--------][----------------] bits
   type    protocol        size
```

### Field of kind `type`
The `type` of a message is an unsigned integer on a single byte (8 bits).

0. `error`
0. `identificationAccepted` -> <udpPortNumber>
0. `identificationDenied`
0. `ping` -> <timeSent>
0. `message` -> [targetID] <message>
0. `messageAll` -> <message>
0. `startCall` -> <targetID>

### Field of kind `protocol` (might me removed later, but uses unused the byte anyway)
The `type` of a message is an unsigned integer on a single byte (8 bits), describing which protocol have been used to send the message.

### Field of kind `size`
The `size` of a message is an unsigned integer on two bytes (16 bits), describing the size of the body comming next.



# Message types

### `identificationAccepted` and `identificationDenied`
After the identification process have been executed, the server either accepts or denies the identification of the client.
If the Client is accpeted, `identificationAccepted` will be sent containing the Udp port number where the client can send its udp data to.
In case of a denie, they both disconnect.

### `ping`
A `ping` is only used to check the delay between a message being sent and its response from the server.

0. `message` and `messageAll`
They both contain a non null terminated array of char. `messageAll` relays the message contained to all clients except the sender while `message` contains an ID when sent to the server and is relayed to the only client matching this ID without the ID.

0. `stratCall`
Contains a target ID with which the client wishes to start a call. If the client were already being called, the message automatically turns into an `acceptCall` and the udp connection between both starts through the server. If the client weren't already being called, the target client receives a startCall from the server with the ID of the caller as argument.

## Body
The body is dynamically created and sent after the Header. Since the header discribs the size of the body, having a dynamic size isn't a problem, the connection just 


# Connection Process
## tcp connection
The first step of a full connection to the server requires a tcp connection. Therefore, the client tries to connect to the fix tcp address of the server. From the server perspective, this connection is placed in a temporary queue of unvalidated connections. It will remain in this queue while the identification step isn't validated.

For the communication, each message received is so is a specific thread refered here as the "Receiving Thread". once this message is fully received (Header then Body if there is one), this message is pushed into a queue that where the owner can pull the message. After pushing the message, the thread returns to receive new messages

Each message being sent is pushed into a specific queue on either the Main Thread (where the user uses the client/server) or the Receiving Thread. This queue will be empited on the "Sending Thread". If the message were pushed into an empty queue, it instantly starts to send messages. If messages are pushed before the end of the send of the first message, those messages will be sent aswell, else, the thread stops.

## identification steps
The second step allow the client to claim to identify as a client of the protocol. This step is devided in 2 substeps.

### 1. Public keys

### 2. Handshake

    // Identification (Client claiming to identify as a client of the protocol):
    //     1. Both send the public key
    //     2. The server sends an handshake encrypted
    //     3. The client resolves and sends the handshake back encrypted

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
0. `identificationAccepted` \<id>
0. `identificationDenied`
0. `ping` \<timeSent>
0. `message` \<targetID> \<message>
0. `messageAll` \<message>
0. `startCall` \<udpPort> \<targetID>
0. `incommingCall` \<callerUdpPort> \<callerUdpAddr> \<callerID>
0. `acceptCall` \<callerUdpPort> \<callerUdpAddr> [\<callerID>]
0. `refuseCall` \<callerID>

### Field of kind `protocol` (might be removed later, but uses an unused byte anyway)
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

### `message` and `messageAll`
They both contain a non null terminated array of char. `messageAll` relays the message contained to all clients except the sender while `message` contains an ID when sent to the server and is relayed to the only client matching this ID without the ID.

### `startCall`, `incommingCall` and `refuseCall`
Contains the caller udp addr aswell as the target ID with which the client wishes to start a call. If the client was already being called, it accept the call after sending a `startCall` back to the original caller and the udp connection between both starts as peer to peer. If the client wasn't already being called, the target client can either accept with `startCall` or refuse with `refuseCall`.

## Body
The body is dynamically created and sent after the Header. Since the header discribs the size of the body, having a dynamic size isn't a problem, the connection just receives the exact number of byte needed to fit the body.
The body is composed of a class Message (containing a vector of std::byte) where it is possible to insert and extract data. The messages works as FIFO stack (first in, first out).


# Connection Process
## Tcp connection step
The first step of a full connection to the server requires a tcp connection. Therefore, the client tries to connect to the fix tcp address of the server. From the server perspective, this connection is placed in a temporary queue of unvalidated connections. It will remain in this queue while the identification step isn't validated.

For the communication, each message received is so is a specific thread refered here as the "Receiving Thread". once this message is fully received (Header then Body if there is one), this message is pushed into a queue that where the owner can pull the message. After pushing the message, the thread returns to receive new messages

Each message being sent is pushed into a specific queue on either the Main Thread (where the user uses the client/server) or the Receiving Thread. This queue will be empited on the "Sending Thread". If the message were pushed into an empty queue, it instantly starts to send messages. If messages are pushed before the end of the send of the first message, those messages will be sent aswell, else, the thread stops.

## Identification steps
The second step allow the client to claim to identify as a client of the protocol. This step is devided in 2 substeps.

### 1. Public keys
To allow a secured connection and the possibility of sending crypted messages. Therefore, each connection contains a cipher, containing a private key, aswell a public key and the target public key.
For the target key to be acquiered, as soon as the connection is established, both parties send their public keys. Those keys will be analysed as valid during the handshake.
Once done, the handshake starts.

### 2. Handshake
The server first compute a random value, encrypt it through the cipher using the XSalsa20 algorithm and send it to the client.

The client, waiting for this random value to arrive receives it and encrypt it throught its owner cypher and the server's public key.

Both the client and the server scramble the random value with a specific but common algorithm.

The client encrypt the scambled value and send it back to the server.

The server receives it and decrypt it, then compare its scrambled value with the one received.

If the value are the same, then the handshake is validated, valitating the identification. If the value was false, it means that either the scambling of the value or one of the 2 public keys is invalid. The server then calls the method `onIdentificationDenied`, send a message `identificationDenied` and cuts the connection.

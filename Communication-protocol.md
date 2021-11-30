# Message structure
A packet is composed of a Header and a Body, both sent seperatly.

## Header
The Header of the packet is composed of 3 fields encoded on 48bits:
```
[----------------][----------------][----------------] bits
       type             size             protocol
```

### Field of kind `type`
The `type` of a message is an unsigned integer on 16 bits.
The user of the class Message must provide an enumeration containing the member last.
The first system type is equal to last + 1.
System types:
0. error
0. publicKey \key
0. proposeHandshake \value
0. resolveHandshake \value
0. identificationAccepted \id
0. identificationDenied
0. authentification \name \password
0. authentificationAccepted
0. authentificationDenied
0. ping

### Field of kind `size`
The `size` of a message is an unsigned integer on two bytes (16 bits), describing the size of the body comming next.

### Field of kind `protocol`
The `type` of a message is an unsigned integer on a two bytes (16 bits) (because the last byte would be unused anyway (linux padding), describing which protocol have been used to send the message.

## Body
The body is dynamically created and sent after the Header. Since the header discribes the size of the body, having a dynamic size isn't a problem, the connection just receives the exact number of byte needed to fit the body.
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

## Authentifications steps
The third step allow the client to claim a secured name. The client must send his nickname and his password in order to be valited or rejected by the server.

Once everything is done, both client and server share the udp port they use for the connection, so the connection ultimatly consist in a tcp + udp connection.
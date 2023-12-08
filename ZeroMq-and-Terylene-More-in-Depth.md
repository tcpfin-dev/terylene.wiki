# duplex heart monitoring system

the ZeroC2's router and publisher will send heartbeats to the terylene's dealer and subscriber socket every 2 seconds, and the terylene will reply back with its own heartbeat. If there's a downtime for one of the terylene, zeroC2 will notify the botmaster, meanwhile if there's a downtime with the zeroC2, the terylene will attempt to reconnect to it.

![ZeroC2](https://github.com/polymaster3313/Polyaccess/assets/93959737/ae1d8bba-2fa4-4446-8fee-f610667dbfd0)

# connection deduplication

Every time a terylene connects to a ZeroC2 server, it will have a special connection ID that is hashed with its public ip and local ip. ZeroC2 will log the connection ID and monitor it with heartbeat. This will effectively prevent double connection from the same device.By using this technique, the server can prevent multiple connections from the same client device. If the same client attempts to establish a new connection while an existing connection is active (based on the same connection ID), the server can reject the new connection or take appropriate action to handle the situation. This implementation can be more resource sufficient for the server and easier load balancing for the future.

![connection deduplication](https://github.com/polymaster3313/Polyaccess/assets/93959737/d3afa189-bc73-439c-b575-d2b9fbb12d59)

# Backoff and Retry

When the ZeroC2 suddenly experience an outrage or connection issue. Terylene will be able detect the server outrage with its duplex heartbeat monitoring. It will then quickly **Backoff** from the server, aborting the connection, and reconnect to it after 30min and have a timeout connection of 5h. This prevents terylene to be lost due to sudden outrage or DDOS from other C2 servers. Exponential backoff enhances the fault tolerance of the client-server communication. When a server outage or connection issue occurs, the client doesn't immediately flood the server with connection attempts, which could exacerbate the problem. Instead, it backs off, reducing the load on the server and the network.


## connection deduplication , Backoff and Retry Demonstration

https://github.com/polymaster3313/Polyaccess/assets/93959737/4315b8ee-97c6-4fa3-9be9-e0b54f3f1cf0

PS: If connection timed out , Terylene will pronounce the C2 as dead, **mother priority** will be activated


# Mother priority

Mother Priority is a noteworthy feature within the ZeroC2 system. Particularly interesting for its role in ensuring the resilience of the Terylene botnet's command and control (C2) infrastructure. Within the Terylene botnet, ZeroC2 categorizes servers into two key roles: 'Mother C2' and 'foster C2.' Mother C2 is the C2 that terylene first ever connected to and its considered its "birthplace", terylene will always remember their mother ip and connection details. The foster C2 is the C2 that the mother transfers the terylene to, named after "foster parents". Mother priority is only activated when the foster is pronounced dead by terylene. Terylene will then abandone the foster and connect to the Mother server, and this time, the timeout connection is 1month before pronouncing the mother as dead. Mother Priority is designed to provide redundancy and fault tolerance. If one C2 server is compromised or unavailable, the botnet can quickly revert to its primary C2 server to maintain control and coordination. 

Addtionally: If the mother is pronounced dead, the terylene will **abort and kill itself**

![mother](https://github.com/polymaster3313/Polyaccess/assets/93959737/197b2d09-8b81-40b6-b73d-e5b14df6c5ff)

# Secure Asynchronous Reverse Shell in ZeroC2
ZeroC2 prioritizes the utmost security in its architecture and employs state-of-the-art, post-quantum encryption techniques to ensure that the shell data transferred between the central control system and the Terylene botnets remains confidential and tamper-proof. This section details the robust mechanisms that make ZeroC2's network traffic impervious to analysis by network security experts.

## Robust Key Exchange Protocol

### Initialization of Secure Communication Channels
Upon initialization, ZeroC2 generates a unique ChaCha20-Poly1305 key for each Terylene botnet to be used exclusively for reverse shell communication. Notably, the key is randomized for each session and botnet, reinforcing the integrity of the communication channel.

### Encrypted Key Distribution
Direct transmission of the ChaCha20-Poly1305 key is inherently insecure, as interception could compromise the entire communication. To mitigate this risk, ZeroC2 encapsulates the key using AES-256 encryption. The corresponding AES key is securely embedded within the Terylene botnet payload binary. ZeroC2 and the Terylene botnet share this AES key, enabling the secure exchange and decryption of the actual session key.

![keyexchange (4)](https://github.com/polymaster3313/terylene/assets/93959737/b0708eb4-3292-4d5a-b765-47d70935eb15)

## Asynchronous Reverse Shell Mechanism

### Simultaneous Command Execution
The asynchronous nature of ZeroC2's reverse shell allows for concurrent execution of multiple commands during a single shell session. This advanced feature empowers operators to manage tasks more efficiently, without being bottlenecked by sequential command processing.

### Real-Time Feedback and Interaction
To achieve a real-time display of the shell activity, ZeroC2 leverages a dedicated router socket that operates within a Goroutine. This router socket is continuously monitoring for incoming shell responses. As soon as a response arrives, it is promptly rendered onto the shell console, allowing for instant feedback and dynamic interaction with the Terylene botnets.

https://github.com/polymaster3313/terylene/assets/93959737/46d1c0b0-00e5-4e7f-9d02-291ad7234ef1
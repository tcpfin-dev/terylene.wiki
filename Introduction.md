# ZeroC2 introduction

ZeroC2 is a decentralized C2 server made in golang and zeromq. It is a C2 server designed for botnet traffic control and carry out ddos attacks , ZeroC2 accepts connection for terylene. It uses the router and publisher sockets to communicate with the terylene botnets. It also has a heartbeat monitoring system to track the activity of the terylene botnets and notifies the botmaster if one of the terylene is dead. It is able to handle multiple of requests without needing to use much resources.

the **Zero** in ZeroC2 stands for:

1. Zero tolerance to fault 
2. Zero centralization
3. Zero touch provisioning

# Terylene introduction 
Terylene is a modified version of the previous mirai botnet using golang instead of C, it has improved feature of the previous version of mirai and able to carry out concurrent tasks. Terylene is self replicating and able to scan the network , identify weak ssh logins, and attempts to inject itself into the vulnerable devices directly, Instead of sending the vulnerable Device to the C2 for the C2 to infect.  Terylene is also able to carry out more Advanced ddos attacks that are adaptable with today's ddos security.

# ZeroMq Description
Zeromq is a very low-level fast asynchronous messaging library that can handle large amounts of connections and requests under seconds. It was able to get a transfer rate of 10,000 messages per 15 milliseconds, or between 66,000 and 70,000 messages/s under low-latency and it was able to beat rabbitmq , kafka and many other network libraries. Additionally , zeromq lightweight and low level library made in C++ uses as little resources as possible while maintaining the best performance

The **Zero** in ZeroMq stands for:
1. Zero broker 
2. Zero cost
3. Zero administrator


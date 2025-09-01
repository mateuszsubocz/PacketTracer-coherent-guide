# Basic terminologies of computer network
A key aspect of this chapter is introducing the reader to the world of networking basics. 
Here, you'll learn what a router and network are by definition, what basic topologies are,
and so on, so you'll know what I'll be covering in subsequent chapters.

As Andrew S. Tanenbaum said:  
"A **computer** network is a collection of autonomous computers 
that are interconnected in such a way that they can exchange information, 
and the connections may be made using various data transmission technologies — 
physical (e.g., optical fiber), wireless (e.g., microwave) or satellite."

That gives us the most basic overwiev of what network is. 

I will quote Tanenbaum once again, this time in the definition of nodes:  
"A **node** in a network is any active element that can send, receive, or forward data packets. 
In practice, nodes include both end devices, such as computers and telephones, and intermediary devices, 
such as **routers** and **switches**."

These two bold nodes will be our dearest and most used devices at the beggining of our adventure with Packet Tracer.
Let's Explain what these are in simplest possible way.

A **router** is a device that connects different networks. It assigns IP addresses to devices on the network
and decides which route data packets should take to reach the correct destination.

A **switch** is a device that connects multiple devices on a single local network. 
It works like an intelligent splitter: when one computer sends data to another, the switch sends it only to that specific recipient,
not to all of them.

At first we will use only a **wired media** which is, as the name suggest a wired media. 
Wired media includes Ethernet cables and optical fiber.

Subsequent network components will be introduced gradually as the complexity of projects and tasks develops.

Now shall we talk about topologies? 

The **bus topolgy**: all devices are connected to a single central cable called a bus. 
![2199,258 520x449](https://github.com/user-attachments/assets/f0bb4458-ec70-4ac3-be97-2b07177a6704)

The **star topology**: all devices are connected to a central node called "hub"

<img width="381" height="470" alt="2230,179 10x12" src="https://github.com/user-attachments/assets/cf3dc5aa-2c36-40a9-b2a7-a518d06dd095" />


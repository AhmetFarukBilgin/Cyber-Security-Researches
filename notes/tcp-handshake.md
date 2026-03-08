# TCP Handshake

## Overview

TCP Handshake (also called the **Three-Way Handshake**) is the process used by the Transmission Control Protocol (TCP) to establish a reliable connection between two hosts before data transmission begins.

TCP is a **connection-oriented protocol**, meaning that both sides must confirm that they are ready to communicate before any actual data is sent.

The handshake ensures:

- both hosts are reachable
- both hosts agree to establish a connection
- sequence numbers are synchronized
- a reliable communication channel is created

A simple real-life analogy can help illustrate this process.

Imagine two friends starting a conversation:

Friend 1: "Hey!"  
Friend 2: "Hey, I hear you!"  
Friend 1: "Great, let's talk."

After this confirmation, the actual conversation begins.

Similarly, TCP performs three steps before data transmission starts.

---

## Attack Technique

The TCP three-way handshake consists of three packets:

STEP 1: **SYN**

Client → Server

The client sends a **SYN (synchronize)** packet to request a connection and propose an initial sequence number.

Client → SYN → Server

STEP 2: **SYN-ACK**
The server acknowledges the request and responds with 
- SYN (to start it's own sequence)
- ACK (to acknowledge the clients's syn)

Server → SYN-ACK → Client

STEP 3: **ACK**
Client → Server
The client confirms the server's response with an ACK packet.

Client → ACK → Server

At this point, the tcp connection is **established**, and data transmission can begin. 

---
## Network Behaviour
During tthe handshake, three packets are exchanged:arec
Client → SYN → Server
Server → SYN-ACK → Client
Client → ACK → Server

Charecteristics of handshake traffic:
-small packets
-no application data 
-establishment of TCP state
-sequence number synchronization

Network monitoring tools (NDR, IDS) can observe these packets to understand connection behaviour.

---
 ## Connection Behaviour
 Because any attacks interact with the handshake process, it is an impoertant observation point for defenders.
 Security monitoring systems may detect:
 - **port scanning activity**
 - **SYN activity**
 - **Connection attempts across many ports**
 - **SYN flood attacks**
For example:
- In a **TCP Connect scan**, the attacker completes full handshake.
- IN a **SYN scan**, the attacker stops after recieving SYN-ACK.
These differences create ditinct patterns in network traffics that defenders can analyze.
---
## Security Implications
Understnading TCP handshake behaviour is critical for:
-intrusion detection systems
-firewall state tracking
-network anomoly detection
-reconnaissance detection

Since many reconnaissance techniques manipulate the handshake process, defenders can use abnormal handshake patterns as indicators of suspicious activity.

---
 ## Referneces 
- RFC 793 – Transmission Control Protocol
- Nmap Network Scanning – Gordon Lyon

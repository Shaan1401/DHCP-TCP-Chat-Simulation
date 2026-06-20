# DHCP Simulation and LAN Chat System

## Project Overview

This project demonstrates a **DHCP (Dynamic Host Configuration Protocol) simulation** along with a **LAN-based chat system** implemented using Python socket programming. The project showcases how devices automatically obtain IP addresses from a DHCP server and how two devices can communicate over a local network.

The implementation was tested using **two laptops connected to the same LAN network**.

---

## Features

### DHCP Simulation

* Automatic IP address allocation
* DHCP DORA process implementation
* IP pool management
* 30-second lease time
* IP release and reuse
* Server-client communication using UDP sockets

### LAN Chat System

* Real-time messaging between two laptops
* Client-server architecture
* Reliable communication using TCP sockets
* Continuous message exchange between client and server

---

## Technologies Used

* Python 3
* Socket Programming
* UDP Protocol (DHCP Simulation)
* TCP Protocol (Chat System)
* JSON for message formatting

---

## Project Structure

```text
DHCP-TCP-Chat-Simulation
│
├── dhcp_server.py
├── dhcp_client.py
├── chat_server.py
├── chat_client.py
├── DHCP Report.docx
├── DHCP SERVER.pptx
└── README.md
```

---

## DHCP Workflow (DORA Process)

The DHCP simulation follows the standard **DORA process**:

1. **Discover** – Client broadcasts a request for an IP address.
2. **Offer** – Server offers an available IP address from its pool.
3. **Request** – Client requests the offered IP address.
4. **Acknowledge** – Server confirms and assigns the IP address.

The server manages an IP pool and tracks allocated addresses.

---

## Lease Time Management

The project implements a **30-second lease time**.

After the lease expires:

* The assigned IP is released
* The IP returns to the available pool
* The address becomes available for reassignment

---

## Chat System Workflow

The chat system uses TCP sockets for reliable communication.

1. Start the chat server
2. Connect the chat client using the server IP address
3. Send messages between client and server
4. Receive replies in real time
5. Continue communication until the connection is closed

---

## How to Run the Project

### Step 1: Start DHCP Server

Run on the server laptop:

```bash
python dhcp_server.py
```

### Step 2: Run DHCP Client

Run on the client laptop:

```bash
python dhcp_client.py
```

### Step 3: Start Chat Server

Run on the server laptop:

```bash
python chat_server.py
```

### Step 4: Start Chat Client

Run on the client laptop:

```bash
python chat_client.py
```

---

## Learning Outcomes

This project helped in understanding:

* DHCP protocol workflow
* Dynamic IP allocation
* Lease time management
* Socket programming concepts
* TCP and UDP communication
* Client-server architecture
* LAN-based communication between devices

---

## Future Improvements

* Multi-client DHCP support
* GUI-based chat application
* File transfer functionality
* DHCP logging and monitoring
* Advanced lease management features

---

## Author

**Shaan Raval**

Networking Project – DHCP Simulation and LAN Chat System

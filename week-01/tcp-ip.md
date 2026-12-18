# TCP/IP

Four layers, and what each one is responsible for.

| Layer | Job |
| --- | --- |
| Application | HTTP, DNS, and everything I actually use |
| Transport | TCP and UDP, getting data between two programs |
| Internet | IP addresses and routing between networks |
| Network access | Frames on the wire, and the hardware |

## TCP vs UDP

**TCP** is reliable. It opens a connection, numbers the segments, acknowledges them, and re-sends what is lost. Slower, and it tracks everything.

**UDP** is fast. No connection, no acknowledgement, no tracking. If a packet is lost it is gone. Good for streaming and DNS.

## The handshake

Three steps before any data moves: `SYN`, `SYN-ACK`, `ACK`. Then the connection is open. Closing it takes four steps, because each side closes on its own.

## The post office

The internet layer is the post office: it does not care what is in the envelope, only that the address gets it to the right building. The transport layer is the envelope, deciding whether it needs a signature on delivery (TCP) or not (UDP).

## OSI model

Seven layers, a teaching model rather than something that runs. The mapping I keep in my head: OSI application, presentation and session all collapse into the TCP/IP application layer.

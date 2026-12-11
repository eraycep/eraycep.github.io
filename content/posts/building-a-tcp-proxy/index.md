---
date: '2026-12-11T21:59:04+03:00'
draft: false
title: 'Building a TCP Proxy in Go: Understanding the Fundamentals'
---

Most of my professional experience involves working with the Linux kernel. Recently, I've been spending more time exploring networking from the userspace side and trying to understand how networking applications interact with the operating system.

Instead of only reading about these concepts, I decided to build something myself.

That is how I started working on `l4proxy`, a small TCP proxy written in Go.

A TCP proxy seemed like a particularly interesting starting point. Its fundamental responsibility is simple: accept a connection, establish another connection, and move data between them. However, once you look beyond that description, you start encountering some interesting questions.

What happens when one side is slower than the other? How should connections be closed? What happens to data while it is being forwarded? How much of this work is handled by the operating system?

These are some of the questions I want to explore throughout this project.

Before getting into the implementation, I want to establish how a TCP proxy actually works.

## What is a proxy?

At its simplest, a proxy is a program that sits between a client and a server.

Without a proxy, the communication path looks like this:

```text
Client <----> Server
```

With a proxy, it becomes:

```text
Client <----> Proxy <----> Server
```

The client sends data to the proxy, which passes it to the server. Data coming from the server follows the same path in the opposite direction.

Conceptually, this is quite simple. What makes it interesting is what happens underneath this seemingly straightforward architecture.

## Where proxies are used

Proxies are everywhere in modern networking infrastructure.

A company may use a proxy to control which websites its employees can reach. A web service may place one in front of multiple servers to provide a single entry point. A database service may use one to distribute incoming connections across several database instances.

There are two common classifications:

- A **forward proxy** acts on behalf of clients. For example, computers in an office may connect through it to reach external websites.
- A **reverse proxy** acts on behalf of servers. Clients connect to the proxy, which forwards their traffic to a server behind it.

`l4proxy` is a reverse proxy. The server behind it is commonly referred to as a **backend**. When a proxy distributes connections across multiple backends, it also acts as a **load balancer**.

Of course, introducing a proxy is not free. We are adding another component to the communication path, introducing additional resource usage and another potential point of failure.

This is one of the aspects I eventually want to investigate: how much overhead does a relatively simple TCP proxy introduce, and where does that overhead come from?

## What makes it a TCP proxy?

One important distinction when building a proxy is the layer at which it operates.

TCP operates at the transport layer, commonly referred to as layer 4. This is where the name `l4proxy` comes from.

TCP provides applications with an ordered, reliable stream of bytes. It handles packet retransmission, ordering and flow control, allowing applications to communicate without implementing these mechanisms themselves.

The word **stream** is particularly important here.

TCP does not preserve application message boundaries.

For example, consider a client that performs two separate writes:

```text
write("hello")
write("world")
```

The receiving application might read:

```text
"helloworld"
```

Or it might receive the same data through several smaller reads:

```text
"hel"
"lowor"
"ld"
```

The bytes remain in order, but the boundaries between individual writes are not preserved.

A TCP proxy does not need to reconstruct these application messages. It does not need to know whether it is forwarding HTTP requests, PostgreSQL queries or traffic belonging to a custom protocol.

Its responsibility is to move bytes between connections.

This is one of the reasons I chose to start at layer 4 rather than building an HTTP proxy. I wanted to focus on connection management, data transfer and the behaviour of TCP itself, without introducing application-level protocol complexity.

## One client, two connections

One of the most important things to understand about this architecture is that there is no single TCP connection extending from the client to the backend.

Instead, there are two independent connections:

```text
           Connection 1          Connection 2
Client <----------------> Proxy <----------------> Backend
```

The proxy acts as a server on the first connection and as a client on the second.

Suppose `l4proxy` listens on port `8080`, while the backend listens on port `9001`.

The connection lifecycle begins as follows:

1. The client connects to the proxy on port `8080`.
2. The proxy accepts the connection.
3. The proxy establishes a new connection to the backend on port `9001`.
4. The proxy begins forwarding data between the two connections.

Each connection has its own TCP handshake:

```text
Client                 Proxy                Backend
  |                      |                      |
  |------- SYN --------->|                      |
  |<---- SYN-ACK --------|                      |
  |------- ACK --------->|                      |
  |                      |                      |
  |                      |------- SYN --------->|
  |                      |<---- SYN-ACK --------|
  |                      |------- ACK --------->|
  |                      |                      |
```

Each connection also maintains its own TCP state, socket buffers, sequence numbers and congestion control mechanisms.

The backend normally sees the proxy's address as the source of the connection, rather than the original client's address.

An interesting consequence of this separation is that an acknowledgment sent to the client does not necessarily mean that the backend has received the corresponding data.

It only means that the proxy's TCP stack has acknowledged those bytes.

The data may still be waiting to be read by the proxy, forwarded to the backend or transmitted by the operating system.

This distinction becomes particularly interesting when we start considering latency, buffering and connection failures.

## A small experiment: seeing the two connections

We can see these connections on Linux with `ss`, a tool that shows sockets.

Open a terminal in the `l4proxy` project directory and start the echo backend:

```sh
go run ./cmd/backend -listen 127.0.0.1:9001
```

In a second terminal, also in the project directory, start the proxy:

```sh
go run ./cmd/proxy -listen 127.0.0.1:8080 -backends 127.0.0.1:9001
```

Both programs use `127.0.0.1`, which keeps this experiment on our own machine.

In a third terminal, connect to the proxy with `nc` (netcat):

```sh
nc 127.0.0.1 8080
```

The backend sends a greeting through the proxy:

```text
backend 127.0.0.1:9001
```

Type a short message and press Enter. The backend sends the same message back. Leave this client connected.

In a fourth terminal, inspect the TCP sockets:

```sh
ss -tnp
```

Here, `-t` selects TCP sockets, `-n` shows addresses and ports as numbers, and `-p` shows the processes using them. To show only connections involving our two service ports, use:

```sh
ss -tnp '( sport = :8080 or dport = :8080 or sport = :9001 or dport = :9001 )'
```

Here is the output from my run, with the process column removed to keep it short:

```text
State Recv-Q Send-Q Local Address:Port  Peer Address:Port
ESTAB 0      0      127.0.0.1:60050     127.0.0.1:8080
ESTAB 0      0      127.0.0.1:34342     127.0.0.1:9001
ESTAB 0      0      127.0.0.1:8080      127.0.0.1:60050
ESTAB 0      0      127.0.0.1:9001      127.0.0.1:34342
```

`ESTAB` means the connection is established. The local address belongs to the socket on that row. The peer address is the other end.

There are four rows because all three programs run on the same machine, so we can see both ends of each connection:

- Port `60050` connects to port `8080`. These two rows belong to the client and the proxy.
- Port `34342` connects to port `9001`. These two rows belong to the proxy and the backend.

The operating system chose ports `60050` and `34342` for the outgoing connections. Your numbers will likely be different. In the process column, the proxy owns the socket at local port `8080` and the socket at local port `34342`.

We can now see the two separate TCP connections, with the proxy holding one end of each. Press Ctrl+C in the client, proxy, and backend terminals when finished.

## Data moves in both directions

Once both connections are established, the proxy needs to forward data in two directions:

```text
Client ---- bytes ----> Proxy ---- bytes ----> Backend
Client <--- bytes ----- Proxy <--- bytes ----- Backend
```

Both directions can be active simultaneously.

We cannot assume that the client always sends data first or that communication follows a simple request-response pattern. Some protocols allow servers to send data immediately after establishing a connection.

In `l4proxy`, the basic approach is to read bytes from one connection and write them to the other.

Go makes this relatively straightforward through its networking and I/O interfaces. However, the simplicity of these interfaces hides a considerable amount of work performed by both the Go runtime and the Linux kernel.

How does Go wait for socket readiness? Does forwarding require copying every byte into a userspace buffer? How does the runtime handle thousands of simultaneous connections?

I want to explore these questions in more detail as the project progresses.

## What if one side is slow?

This is where things start becoming particularly interesting to me.

Imagine that a client sends data faster than the backend can consume it.

```text
Fast Client ----> Proxy ----> Slow Backend
```

At first, data can accumulate in socket buffers. However, these buffers have limited capacity.

If the backend continues reading slowly, the proxy's writes towards it may eventually have to wait. As a result, the proxy reads less data from the client.

The client-facing receive buffer begins to fill, and TCP can advertise a smaller receive window to the client, limiting how much additional data it can send.

This is TCP flow control.

The pressure created by the slow backend can propagate through the proxy and eventually reach the client. This behaviour is commonly referred to as **backpressure**.

What I find interesting about this is that the two TCP connections are independent, yet the behaviour of one can indirectly influence the other through the proxy.

A proxy that continuously reads from the client without respecting the speed of the backend could end up accumulating excessive amounts of data in memory.

Understanding how these mechanisms interact is one of the areas I want to investigate further, particularly through controlled experiments involving slow clients and backends.

## Closing a connection

Establishing and forwarding connections is only part of the problem. Closing them correctly is another.

A TCP connection is bidirectional, and each direction can be closed independently.

A client may finish sending data while still expecting a response from the backend.

TCP uses a `FIN` segment to indicate that one endpoint has finished sending data. The other endpoint can continue sending data in the opposite direction.

This is commonly referred to as a **half-close**.

A proxy needs to preserve this behaviour across its two connections.

For example:

```text
Client                 Proxy                Backend
  |                      |                      |
  |------- Data -------->|------- Data -------->|
  |------- FIN --------->|------- FIN --------->|
  |                      |                      |
  |<------ Data ---------|<------ Data ---------|
  |<------ FIN ----------|<------ FIN ----------|
```

If the proxy closes both connections immediately after the client finishes sending, it may prevent the backend from delivering its remaining response.

Instead, it should finish forwarding the remaining bytes, close the appropriate sending direction, and keep the return path available.

This is a good example of how a seemingly simple forwarding operation introduces subtle connection lifecycle requirements.

It is also a subject I plan to cover in a separate article, including how Go exposes TCP half-close functionality.

## What's next?

The fundamental responsibilities of `l4proxy` are relatively simple:

- Accept incoming TCP connections.
- Establish connections to backends.
- Forward data in both directions.
- Handle the lifecycle of each connection correctly.

However, my goal with this project goes beyond implementing those four operations.

I want to use the proxy as an environment for experimenting with networking behaviour, understanding the interaction between Go and Linux, and eventually investigating network performance and observability.

Some of the subjects I want to explore in upcoming articles include:

- Go's network poller and its interaction with `epoll`.
- How `io.Copy` transfers data between TCP sockets.
- Zero-copy networking with `splice`.
- TCP half-close and graceful connection termination.
- Socket buffers and backpressure.
- Measuring proxy throughput and latency.
- Using eBPF to observe TCP connection behaviour.

For now, this article establishes the networking fundamentals behind the project.

In the next article, I plan to move from these concepts to the actual implementation of `l4proxy` and examine how the Go networking APIs interact with the Linux kernel.

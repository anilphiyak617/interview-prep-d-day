# Chapter 2: gRPC (Google Remote Procedure Call)

## What is gRPC?
gRPC is a high-performance, open-source universal RPC framework developed by Google. It allows a client application to directly call a method on a server application on a different machine as if it were a local object.

It depends heavily on **HTTP/2** for transport and **Protocol Buffers (Protobuf)** as the interface description language (IDL) and message interchange format.

---

## Core Concepts

### 1. Protocol Buffers (Protobuf)
- Mechanisms for serializing structured data (like XML or JSON), but smaller, faster, and simpler.
- You define how you want your data to be structured once, then you can use special generated source code to easily write and read your structured data to and from a variety of data streams and using a variety of languages.
- Binary format (not human-readable text like JSON).

### 2. HTTP/2 Transport
- **Multiplexing:** Multiple requests can be sent over a single TCP connection.
- **Header Compression:** Reduces overhead (HPACK).
- **Server Push:** Server can send resources to the client before they are requested.
- **Binary Protocols:** Efficient parsing and compact wire format.

---

## 4 Types of Service Methods

1. **Unary RPCs:** client sends a single request and gets back a single response (like a normal function call).
2. **Server Streaming RPCs:** client sends a request and gets a stream to read a sequence of messages back.
3. **Client Streaming RPCs:** client writes a sequence of messages and sends them to the server, then waits for the server to read them and return a response.
4. **Bidirectional Streaming RPCs:** both sides send a sequence of messages using a read-write stream. The two streams operate independently.

---

## gRPC vs REST

| Feature | gRPC | REST |
| :--- | :--- | :--- |
| **Protocol** | HTTP/2 | HTTP/1.1 (usually) |
| **Payload** | Protobuf (Binary) | JSON (Text) |
| **Contract** | Strict (.proto file) | Loose (OpenAPI/Swagger) |
| **Streaming** | Client, Server, Bi-directional | Difficult (WebSockets/SSE needed) |
| **Browser Support** | Limited (requires gRPC-Web) | Universal |
| **Performance** | High (low latency) | Medium |
| **Use cases** | Microservices, Internal APIs | Public APIs, Web Clients |

---

## Pros & Cons

### Pros
- **Performance:** Smaller message sizes and faster serialization/deserialization.
- **Code Generation:** Auto-generate client and server stubs in multiple languages.
- **Streaming:** First-class support for streaming.
- **Deadlines/Timeouts:** Built-in support.

### Cons
- **Limited Browser Support:** Cannot call gRPC service directly from a browser (needs proxy/gRPC-Web).
- **Not Human Readable:** Binary format makes debugging harder (need tools like `grpcurl`).
- **Learning Curve:** Protobuf and tools add complexity compared to simple JSON/REST.

---

## Example: Microservices Communication
Perfect for internal communication between microservices where low latency and strict contracts are crucial.

```protobuf
// example.proto
service UserService {
  rpc GetUser (UserRequest) returns (UserResponse);
}

message UserRequest {
  string user_id = 1;
}

message UserResponse {
  string name = 1;
  int32 age = 2;
  string email = 3;
}
```

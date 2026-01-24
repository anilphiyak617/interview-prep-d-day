# gRPC Introduction

## Core Concepts

1. **Inter-service Communication**: Makes an inter-service process call feel just like a local function call.
2. **Stubs**: Auto-generated code that handles the conversion of native objects to wire format and vice versa.
3. **Proto Files**: Definitions for the service interfaces and messages.
4. **Standardization**: precise communication across a polyglot architecture (multiple languages).
5. **RPC Runtime**: Handles the network transport and marshalling/unmarshalling coordination.

## Terminology

### Marshalling
Taking the in-memory data structure and converting into a format in which it can be stored and retrieved (serialization).

### Unmarshalling
Taking the transmitted representation and reconstructing the original in-memory data structure or object (deserialization).

## Architecture Flow Example

**Scenario**: Auth Service (Golang) -> Notification Service (Java)

1. **Client (Auth Service)**:  
   - Application calls a method on the **Stub**.
   - Input (e.g., a Golang Struct) is **marshalled** by the component.
   - **RPC Runtime** sends it over the network.

2. **Network**

3. **Server (Notification Service)**:
   - **RPC Runtime** receives the request.
   - Data is **unmarshalled** by the **Stub** into a native Java object.
   - The actual service logic is executed.

## Development Workflow

1. The first step is to create the interface definition in a `.proto` file.
2. **Stubs** are auto-generated (like a module) based on the interface defined in the `.proto` files.

## Questions 

1. What is multiplexing?
2. What is proto-buff?
3. What is STUB?

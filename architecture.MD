# Design Proposal: JSON-RPC 2.0 Protocol for kotlinx-rpc

## 1. Overview

This document proposes the addition of a first-party **JSON-RPC 2.0** protocol implementation to the `kotlinx-rpc` ecosystem.
JSON-RPC is a JSON-based wire protocol for remote procedure calls (RPC). It allows for notifications (data sent to the server that does not require a response) and for multiple calls to be sent to the server which may be answered asynchronously.

The JSON-RPC protocol is transport-independent and can be carried over many different data transport protocols, including HTTP, WebSocket, and TCP. It does not directly provide any support for authentication or authorization.

## 2. Motivation

Since `kotlinx-rpc` is transport and protocol agnostic, it is a relatively easy task to provide more protocols (compared to building a separate library for a certain protocol).

RPC protocols are often replaceable if we have control over server and client sides. Therefore `gRPC` is widely used just because of stability and feature competence, and `kRPC` is made specifically for Kotlin. But supporting more protocols "out of the box" gives a better development experience and gives users possibilities to communicate with existing servers.

**JSON-RPC is especially needed for:**

* Existing blockchain nodes (Ethereum, Bitcoin) and for some specific API requests.
* Easier debugging: As the name implies, sending data as JSON provides easier debugging and communication with web technologies, as JSON format is native for the WEB.

## 3. Design Philosophy

Main aspects of the design:

* **kotlinx Synergy:** Heavy reliance on `kotlinx.serialization` for serialization of RPC messages and `kotlinx.coroutines` for performing multiple calls/invokes at the same time.
* **Transport Agnostic:** The protocol logic must be decoupled from the transport layer. It should work over WebSockets, HTTP, TCP.
* **Completeness:** All JSON-RPC 2.0 features included (Notifications, Batches, Errors).

## 4. Architecture

### 4.1 Global

To make the protocol work we need both server and client parts. Instead of creating new interfaces, we will implement the core protocol APIs provided by `kotlinx-rpc`.

We will have some layers and each one will rely on lower levels. In the code, we should use interfaces to avoid relying on specific implementation and make our code flexible, testable, and scalable.

### 4.2 Core Data

To provide **Transport Agnostic** behavior, we have to use an abstraction layer.
As it goes from JSON-RPC 2.0 specification, we have to pass one of the following types of messages to our sender:

* Request object
* Notification
* Response object (Success or Failure)
* Batch

We will use a sealed interface hierarchy marked as `@Serializable`.

```kotlin
@Serializable(with = JsonRpcMessageSerializer::class)
sealed interface JsonRpcMessage

// --- Client Messages ---
sealed interface JsonRpcClientMessage : JsonRpcMessage

@Serializable
data class JsonRpcRequest(
    val jsonrpc: String = "2.0",
    val method: String,
    val params: JsonElement? = null,
    val id: JsonElement // id can be String, Number, or Null
) : JsonRpcClientMessage

@Serializable
data class JsonRpcNotification(
    val jsonrpc: String = "2.0",
    val method: String,
    val params: JsonElement? = null
) : JsonRpcClientMessage

// --- Server Responses ---
sealed interface JsonRpcResponse : JsonRpcMessage {
    val id: JsonElement?
}

@Serializable
data class JsonRpcSuccess(
    val jsonrpc: String = "2.0",
    override val id: JsonElement,
    val result: JsonElement
) : JsonRpcResponse

@Serializable
data class JsonRpcFailure(
    val jsonrpc: String = "2.0",
    override val id: JsonElement? = null,
    val error: JsonRpcErrorBody
) : JsonRpcResponse

@Serializable
data class JsonRpcErrorBody(
    val code: Int,
    val message: String,
    val data: JsonElement? = null
)

// --- Batch ---
@Serializable(with = JsonRpcBatchSerializer::class)
data class JsonRpcBatch(
    val messages: List<JsonRpcMessage>
) : JsonRpcMessage

```

We also need a **Custom Serializer** (`JsonRpcMessageSerializer`) to find specific elements in our JSON (checking if "method", "result", or "error" exists) to choose the right class.

### 4.3 Endpoint and IDs

The Endpoint is an edge gate of our protocol. It uses the transporter to send and receive data.

* **ID Generation:** `id` is needed only by the client part to match the request with the response. This can be generated using an atomic counter.
* **Correlation:** When the client sends a request, it must remember the `id`. When the response comes back, we match the `id` to complete the call.

## 5. Transporters

Transporters provide us with some level of abstraction, but they need an actual implemented layer for transporting http/https, websocket etc.
The interface of transporters should provide us with:

* `send()`: Sends info to the other endpoint.
* `receive()`: Suspends until the next RPC message from a peer endpoint is received and then returns it.

**JSON-RPC has to see it as a black box.** As it is not a part of protocol architecture we will skip its implementation details.

```kotlin
public interface RpcTransport : CoroutineScope {
    public suspend fun send(message: String)
    public suspend fun receive(): String
}

```

## 6. Configuration

All configuration that could be changed by the user should be in a Configuration object. It is divided for `JsonRpcServerConfiguration` and `JsonRpcClientConfiguration` parts. Each of them should be structured to provide DSL-like configuration (for example, strictly checking JSON keys or custom error mapping).

## 7. Cycle of Use

Here is how the system works in practice:

1. **Server Setup:** We create a server and register a service.
```kotlin
val server = rpcServer(MyTransport()) {
    install(JsonRpcProtocol)
    registerService<MyService> { MyServiceImpl() }
}

```


2. **Client Setup:** We create a client.
```kotlin
val client = rpcClient(MyTransport()) {
    install(JsonRpcProtocol)
}
val service = client.withService<MyService>()

```


3. **The Call:**
* `kotlinx-rpc` calls the protocol's send function.
* We process data from the call and go to the Endpoint.
* The message is transformed to `JsonRpcRequest` and serialized.
* It leaves the edge of our protocol and enters the transport "black box".


4. **Handling:**
* The Server Transport receiver suspends until it gets the data from the network.
* It calls the endpoint’s `handleMessage()`.
* The Endpoint (in a new coroutine) processes the message and uses callbacks (provided with `registerService`).
* It gets a returning value, creates a `JsonRpcSuccess`, and sends it backward to the client.



## 8. Notifications

We have to mark service’s functions that are JSON-RPC Notifications.

* We can use a custom annotation: `@JsonRpcNotification`.
* The endpoint just has to check if our service’s function is annotated or not.
* If it is a notification, we **don't wait for a response** (Client side) and **don't send a response** (Server side).

## 9. Batches

As `kotlinx-rpc` doesn't provide batches, we have to implement it.
Instead of manual handling, we can provide a **Batch Scope** (DSL) for the client.

**Logic:**

1. We call `client.batch { ... }`.
2. Inside this block, instead of calling `send()` immediately, the endpoint collects the requests into a list.
3. At the end of the block, it creates a `JsonRpcBatch` object containing all messages.
4. It sends the batch as a JSON Array.
5. When the response (JSON Array) comes back, the endpoint processes them and matches them to the calls by `id`.

**Sample:**

```kotlin
client.batch {
    val id = 123
    val a = async { service.getName(id) }
    val b = async { service.getAge(id) }
}
```

So we have to implement
`suspend fun <R> RpcClient.batch(block: suspend CoroutineScope.() -> R): R`

We should use `coroutineContext` to say that we want our function to be on specific batch

And then check if specific context exist with the EndPoint

At the end of `RpcClient.batch()` we have to say to our endpoind to send data

## 10. Error Handling

We need to map Kotlin Exceptions to `JsonRpcErrorBody`.

* **Standard Errors:** If the JSON is broken or method is missing, we use standard codes (like `-32700`, `-32601`).
* **Service Errors:** If the service implementation throws an exception, we catch it and wrap it in a `JsonRpcFailure` message.

## 11. Flow Support (Streaming)

Since JSON-RPC 2.0 is strictly a Request-Response protocol, it does not have native support for streaming (sending multiple values over time). However, `kotlinx-rpc` relies heavily on Kotlin `Flow`, so we must provide a way to support **Server Streaming** (functions that return `Flow<T>`).

To achieve this, we will use the **Subscription Pattern** via Notifications. This feature requires a persistent transport connection (like **WebSockets** or **TCP**), as it will not work effectively over standard HTTP.

### 11.1 The Mechanism

When a client calls a function that returns `Flow<T>`, the protocol splits the process into three stages: Handshake, Streaming, and Termination.

1. **Handshake (Initiation):**
* The Client sends a standard `JsonRpcRequest`.
* The Server registers the flow and generates a unique `streamId`.
* The Server responds immediately with a `JsonRpcSuccess` containing the `streamId` (instead of the final result).


2. **Streaming (Data Transfer):**
* For every item emitted by the Flow on the server, the server sends a **Notification** to the client.
* These notifications use a special internal method (e.g., `rpc.stream.next`) and contain the `streamId` and the `data`.


3. **Termination:**
* When the Flow completes, the server sends a "Close" notification (e.g., `rpc.stream.close`).
* If the client cancels the Flow, it sends a "Cancel" notification to the server to stop the work.



### 11.2 Example Payload Structure

**Step 1: Client Request**

```json
{
  "jsonrpc": "2.0",
  "method": "stockService.getUpdates",
  "params": ["APPL"],
  "id": 1
}

```

**Step 2: Server Handshake Response**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": { "streamId": "guid-12345" } 
}

```

**Step 3: Server Sends Data (Notifications)**
The protocol implementation automatically converts flow emissions into these messages:

```json
{
  "jsonrpc": "2.0",
  "method": "rpc.stream.next",
  "params": { "streamId": "guid-12345", "value": {...} }
}

```

**Step 4: Stream Close**

```json
{
  "jsonrpc": "2.0",
  "method": "rpc.stream.close",
  "params": { "streamId": "guid-12345" }
}

```

### 11.3 Integration with kotlinx-rpc

On the client side, the `JsonRpcProtocol` implementation will intercept the response. When it sees a `streamId` result for a function returning `Flow`, it creates a `channelFlow`. It listens for incoming notifications matching that ID and emits them to the user. When the "Close" notification arrives, it closes the Flow.
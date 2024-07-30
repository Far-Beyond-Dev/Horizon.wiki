## Network Listeners

## `getOnlinePlayers`

### Overview

The `getOnlinePlayers` listener is a network event handler designed for querying the list of currently online players in a multiplayer game. This listener is crucial for client-side implementations where a player or game client needs to obtain an updated list of other players currently connected to the server.

### Purpose

This event listener responds to a client request for the current online players. It retrieves the list of active players from the server's state, formats it into a JSON array, and sends it back to the requesting client.

### Code Description

```rust
let players_clone: Arc<Mutex<Vec<Player>>> = Arc::clone(&players);
socket.on(
    "getOnlinePlayers",
    move |socket: SocketRef, _: Data<Value>, _: Bin| {
        info!("Responding with online players list");
        let players: std::sync::MutexGuard<Vec<Player>> = players_clone.lock().unwrap();
        let online_players_json = serde_json::to_value(
            players
                .iter()
                .map(|player| json!({ "id": player.socket.id }))
                .collect::<Vec<_>>(),
        )
        .unwrap();
        debug!("Player Array as JSON: {}", online_players_json);
        socket.emit("onlinePlayers", online_players_json).ok();
    },
);
```

### Key Components

- **`players_clone: Arc<Mutex<Vec<Player>>>`**: A thread-safe reference to the list of all active players. This is shared among different threads or tasks to ensure synchronized access.
  
- **`socket.on("getOnlinePlayers", ...)`**: Registers an event listener for the `getOnlinePlayers` event, which is triggered by a client request.

- **`let players: std::sync::MutexGuard<Vec<Player>> = players_clone.lock().unwrap();`**: Acquires a lock on the player list to safely read the current state.

- **`serde_json::to_value(...)`**: Serializes the list of online players into JSON format. Each player is represented by their unique `id`.

- **`socket.emit("onlinePlayers", online_players_json).ok();`**: Sends the JSON-formatted list of online players back to the client.

### Error Handling

- **Locking Error**: The `unwrap()` method is used when acquiring the lock, which may cause the server to panic if the lock cannot be acquired. In a production system, more robust error handling should be considered.

- **Serialization Error**: `serde_json::to_value` may fail if the player data is not serializable. The `unwrap()` method ensures that any serialization issues will result in a panic.

To show how to handle the `getOnlinePlayers` listener in Unreal Engine 5 (UE5) using the Socket.IO plugin via Blueprints, follow these steps. This guide assumes you have already set up the Socket.IO plugin in UE5.

#### 3. **Setup Socket.IO Events**

- **Open the Event Graph**: Switch to the Event Graph of your `SocketIOManager` Blueprint.

- **Bind to Socket.IO Events**:
  1. **Find the `On Connected` Event**: Drag the `OnConnected` event node into the graph and connect it to a `Connect` function call if needed.
  
  2. **Handle the `onlinePlayers` Event**:
     - Drag from the `SocketIOComponent` and find the `Bind Event to` node.
     - Select `Bind Event to` and set it to `onlinePlayers` event.
     - Create a custom event in the graph to handle the response.

- **Process the Online Players Response**:
  - Create a custom event named `HandleOnlinePlayers` or similar.
  - Add an `Input` pin of type `JSON` to handle the JSON data received.
  - Use the `JSON` nodes to parse and process the JSON data into usable player information.

#### 4. **Blueprint Nodes Setup**

Here's a step-by-step visual representation of how your Blueprint nodes should be connected:

1. **Connect to Socket.IO Server**:
   - `SocketIOComponent` → `Connect` node.

2. **Bind to `onlinePlayers` Event**:
   - `SocketIOComponent` → `Bind Event to` → Custom Event `HandleOnlinePlayers`.

3. **Handle Online Players Data**:
   - **Custom Event**: `HandleOnlinePlayers` with an input parameter for the JSON data.
   - Use `Parse JSON` nodes to convert the JSON array into an array of player IDs or objects.
   - Update UI or internal player list with the processed data.

#### Example Blueprint Setup

1. **Connect to Server**:
   - **Event BeginPlay**: Connect to the server using the `SocketIOComponent`'s `Connect` function.

2. **Bind `onlinePlayers` Event**:
   - **Event OnConnected**: Bind the `onlinePlayers` event to the `HandleOnlinePlayers` event.

3. **Handle Online Players**:
   - **Custom Event HandleOnlinePlayers**:
     - **Input JSON Data**: Parse using `JSON` nodes.
     - **Update Player List**: Use the parsed data to update the game state or UI.

### Visual Blueprint Nodes

Here's a simplified visual representation of how the nodes might look in the Blueprint:

1. **Event BeginPlay**:
---
![image](https://github.com/user-attachments/assets/e83716b3-19ff-4792-a8fe-847152c8ad75)

2. **Bind to Socket.IO Event**:
---
![image](https://github.com/user-attachments/assets/17b4cf55-19a3-4d2c-abd5-6c0f4fec269d)

3. **Handle Incoming Data**:
---
![image](https://github.com/user-attachments/assets/43452ac5-461a-4d79-adf6-b412dcc30c04)


### Notes

- Ensure that the server and client code are synchronized regarding the format and semantics of the `onlinePlayers` event JSON.
- Pagination mechanisms will be added later to support dealing with a large number of players.
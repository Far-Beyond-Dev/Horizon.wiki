# `getPlayersWithLocations`

#### What It Does

The `getPlayersWithLocations` listener sends a list of all players and their locations to the requesting client.

#### How It Works

1. **Client Request**: A game client requests player locations.
2. **Server Response**: The server gathers player data, including their locations, converts it to JSON, and sends it back to the client.

#### Code Breakdown

```rust
let players_clone: Arc<Mutex<Vec<Player>>> = Arc::clone(&players);

socket.on(
    "getPlayersWithLocations",
    move |socket: SocketRef, _: Data<Value>, _: Bin| {
        info!("Responding with players and locations list");
        let players: std::sync::MutexGuard<Vec<Player>> = players_clone.lock().unwrap();
        println!("{}", Data.to_value());
        let players_with_locations_json = serde_json::to_value(
            players
                .iter()
                .map(|player| json!({
                    "id": player.socket.id,
                    "transform": player.transform.as_ref().unwrap().location
                }))
                .collect::<Vec<_>>(),
        )
        .unwrap();
        info!(
            "Players with Locations as JSON: {}",
            players_with_locations_json
        );
        socket.emit("playersWithLocations", players_with_locations_json).ok();
    },
);
```

#### Key Parts

- **`players_clone`**: A safe way to access the list of players.
- **`socket.on("getPlayersWithLocations", ...)`**: Listens for the `getPlayersWithLocations` event.
- **`players.lock()`**: Retrieves the player list safely.
- **`serde_json::to_value(...)`**: Converts player and location data to JSON.
- **`socket.emit("playersWithLocations", players_with_locations_json)`**: Sends the JSON data to the client.

#### Error Handling

- **Lock Issues**: Failure to acquire the lock may crash the server. Better handling is needed.
- **Serialization Issues**: Problems with JSON conversion may also cause crashes. Improved error handling recommended.

---

### `broadcastMessage`

#### What It Does

The `broadcastMessage` listener sends a message to all connected players.

#### How It Works

1. **Client Request**: A client sends a message to be broadcasted to all players.
2. **Server Response**: The server sends this message to every connected player.

#### Code Breakdown

```rust
let players_clone: Arc<Mutex<Vec<Player>>> = Arc::clone(&players);

socket.on("broadcastMessage", move |data: Data<Value>, _: Bin| {
    let players: std::sync::MutexGuard<Vec<Player>> = players_clone.lock().unwrap();
    for player in &*players {
        player.socket.emit("broadcastMessage", data.clone()).ok();
    }
});
```

#### Key Parts

- **`players_clone`**: Provides safe access to the list of players.
- **`socket.on("broadcastMessage", ...)`**: Listens for the `broadcastMessage` event.
- **`players.lock()`**: Gets the player list safely.
- **`player.socket.emit("broadcastMessage", data.clone())`**: Sends the message to each player.

#### Error Handling

- **Lock Issues**: If the lock fails, the server might crash. Better handling is suggested.
- **Emit Issues**: There’s no explicit error handling for message sending. Consider adding it for robustness.
---

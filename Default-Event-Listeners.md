## Network Listeners

### `getOnlinePlayers`

#### What It Does

The `getOnlinePlayers` listener fetches and sends a list of all online players in the game.

#### How It Works

1. **Client Request**: The game client asks the server for the list of online players.
2. **Server Response**: The server gathers the list, converts it to JSON, and sends it back to the client.

#### Code Breakdown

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

#### Key Parts

- **`players_clone`**: A safe way to access the list of players.
- **`socket.on("getOnlinePlayers", ...)`**: Sets up the listener for the event.
- **`players.lock()`**: Safely retrieves the list of players.
- **`serde_json::to_value(...)`**: Converts player list to JSON.
- **`socket.emit("onlinePlayers", online_players_json)`**: Sends the JSON to the client.

#### Error Handling

- **Lock Issues**: May cause server crash if lock fails. Better handling needed for production.
- **Serialization Issues**: JSON conversion errors may also cause crashes. Improved handling recommended.

---

### Setting Up in UE5 Blueprints

To implement `getOnlinePlayers` using UE5’s Blueprint system:

#### Visual Blueprint Nodes

---
1. **Event BeginPlay**:

![BeginPlay Example](https://github.com/user-attachments/assets/e83716b3-19ff-4792-a8fe-847152c8ad75)

2. **Bind Event**:

![Bind Event Example](https://github.com/user-attachments/assets/17b4cf55-19a3-4d2c-abd5-6c0f4fec269d)

3. **Handle Data**:

![Handle Data Example](https://github.com/user-attachments/assets/43452ac5-461a-4d79-adf6-b412dcc30c04)

#### Notes

- **Sync**: Ensure server and client JSON formats match.
- **Future**: Pagination for large player lists will be added.

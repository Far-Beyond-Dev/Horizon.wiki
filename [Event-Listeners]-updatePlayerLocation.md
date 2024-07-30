Here's a documentation entry for the `UpdatePlayerLocation` event based on the format you provided:

---

# `updatePlayerLocation`

#### What It Does

The `UpdatePlayerLocation` listener updates a player's location on the server based on the data received from the client.

#### How It Works

1. **Client Request**: The game client sends an event with the new location data and a binary payload.
2. **Server Processing**: The server parses the location data, updates the corresponding player's location, and then sends a confirmation back to the client.

#### Code Breakdown

```rust
let players_clone: Arc<Mutex<Vec<Player>>> = Arc::clone(&players);
socket.on(
    "UpdatePlayerLocation",
    move |socket: SocketRef, Data::<Value>(data), Bin(bin)| {
        info!(
            "Received event: UpdatePlayerLocation with data: {:?} and bin: {:?}",
            data, bin
        );
        // Extract location from data
        match serde_json::from_value::<Translation>(data.clone()) {
            Ok(translation) => {
                let mut players: std::sync::MutexGuard<Vec<Player>> = players_clone.lock().unwrap();
                if let Some(player) = players.iter_mut().find(|p: &&mut Player| p.socket.id == socket.id)
                {
                    player.transform.as_mut().unwrap().location = Some(translation);
                    info!("Updated player location: {:?}", player);
                } else {
                    info!("Player not found: {}", socket.id);
                }
            }
            Err(err) => {
                info!("Failed to parse location: {:?}", err);
            }
        }
        socket.bin(bin).emit("messageBack", data).ok();
    },
);
```

#### Key Parts

- **`players_clone`**: A safe reference to the list of players.
- **`socket.on("UpdatePlayerLocation", ...)`**: Sets up the listener for the `UpdatePlayerLocation` event.
- **`serde_json::from_value::<Translation>(data.clone())`**: Parses the received JSON data into a `Translation` object.
- **`players.lock()`**: Safely accesses the list of players.
- **`players.iter_mut().find(...)`**: Finds the player associated with the current socket ID.
- **`player.transform.as_mut().unwrap().location = Some(translation)`**: Updates the player's location.
- **`socket.bin(bin).emit("messageBack", data)`**: Sends a confirmation message back to the client.

#### Error Handling

- **Parsing Errors**: If the JSON data cannot be parsed into a `Translation`, an error message is logged.
- **Lock Issues**: If the lock on the player list fails, it could crash the server. Enhanced error handling is recommended.
- **Player Not Found**: Logs a message if the player is not found in the list.

---

### Setting Up in UE5 Blueprints

To implement `UpdatePlayerLocation` using UE5’s Blueprint system:

#### Visual Blueprint Nodes

---
1. **Event BeginPlay**:

{To Be added}

2. **Bind Event**:

{To Be added}

3. **Handle Data**:

{To Be added}

#### Notes

- **Sync**: Ensure that the format of location data matches between the server and client.
- **Future**: Consider adding validations for the location data to prevent invalid updates.

---
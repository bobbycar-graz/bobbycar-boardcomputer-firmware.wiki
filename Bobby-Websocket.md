Per default, the websocket client on the bobbycar will enter statistics mode (mode 0). The bobbycar can only start to send data if the cloud has send a hello-message. This message looks like the following:
```json
{
    "type": "hello",
    "supports": [
        "stats",
        "coredump",
        "remote-viewer"
    ]
}
```

Hello message from bobbycar:
```json
{"type":"hello","name":"bobby","res":"240x320","pass":"Passwort123","key":"SECRET_ACCESS_KEY"}
```

Hello response from server:
```json
{"type":"hello","supports":["remote-viewer"]}
```
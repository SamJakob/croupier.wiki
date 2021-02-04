# Connecting and the Reconnect Policy

* [Connect to a server](#connect-to-a-server)
* [Detecting connection loss](#detecting-connection-loss)
* [Auto-reconnecting to the server](#auto-reconnecting-to-the-server)

## Connect to a server
```dart
// Instantiate the client.
var socket = SocketClusterClient(
  hostname: 'localhost',
  port: 3000,
  ackTimeout: 500,
);

// Connect to the server.
await socket.connect();
```
If you do not explicitly call [`.connect`](https://pub.dev/documentation/croupier/latest/croupier/SocketClusterClient/connect.html), the client will automatically connect when you call [`.transmit`](https://pub.dev/documentation/croupier/latest/croupier/SocketClusterClient/transmit.html) or [`.invoke`](https://pub.dev/documentation/croupier/latest/croupier/SocketClusterClient/invoke.html), though it's recommended that you do call [`.connect`](https://pub.dev/documentation/croupier/latest/croupier/SocketClusterClient/connect.html) explicitly so you can be sure the client has connected before you attempt to use it.

Additionally, if you use [`.send`](https://pub.dev/documentation/croupier/latest/croupier/SocketClusterClient/send.html) the data is directly passed to the socket stream so you'll need to make sure the socket has properly connected before you call it.

## Detecting connection loss
When the socket is disconnected from the server either by the server or by the client, the [`SCEvent.DISCONNECT`](https://pub.dev/documentation/croupier/latest/croupier/SCEvent-class.html) event is triggered (by the underlying `dart:io` WebSocket). You can subscribe to [`SCEvent.DISCONNECT`](https://pub.dev/documentation/croupier/latest/croupier/SCEvent-class.html) with the [`.on`](https://pub.dev/documentation/croupier/latest/croupier/SocketClusterClient/on.html) method like so:
```dart
socket.on(SCEvent.DISCONNECT, () {
  print("Disconnected from server!");
});
```

The [`SCEvent.READY`](https://pub.dev/documentation/croupier/latest/croupier/SCEvent-class.html) event is emitted when the client has successfully completed a handshake with the server both when the connection has been first established and when it is re-established:
```dart
socket.on(SCEvent.READY, () {
  print("Connected to the server!");
});
```

## Auto-reconnecting to the server
Croupier supports auto-reconnecting to the server if it has not been explicitly disconnected by means of a [ReconnectPolicy](https://pub.dev/documentation/croupier/latest/croupier/ReconnectPolicy-class.html).

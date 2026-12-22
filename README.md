# m_extension_server

Flutter plugin for running M-Extension-Server:

- Android: in-process Dalvik extension bridge.
- macOS, Linux, Windows: standalone Java process.

iOS is not declared in `pubspec.yaml`: the server's build for it is no longer
published, and without it the OpenJDK runtime that `ios/` embeds has nothing to run.

```dart
await MExtensionServer().startServer(port);
await MExtensionServer().stopServer();
```

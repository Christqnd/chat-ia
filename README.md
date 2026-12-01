# chat-ia: chat en tiempo real con Java y Angular

Chat multiusuario con un backend en **Java puro** (sockets y hilos, sin frameworks) y un frontend en **Angular**.

## Arquitectura

```
Navegador (Angular)  ──WebSocket──>  WebSocketServer (Java, puerto 12346)  ──TCP──>  Servidor de chat (Java, puerto 12345)
```

- **`backend/Servidor.java` y `ManejadorCliente.java`:** servidor de chat TCP que atiende a cada cliente en su propio hilo y retransmite los mensajes.
- **`backend/WebSocketServer.java` y `WebSocketClient.java`:** puente WebSocket implementado a mano: handshake (`Sec-WebSocket-Accept` con SHA-1 y Base64), un hilo por conexión y difusión a todos los clientes conectados.
- **`backend/Cliente.java`:** cliente de consola para probar el servidor TCP.
- **`front/`:** aplicación Angular que se conecta al puente WebSocket.

## Ejecución

```bash
# Backend
cd backend
javac *.java
java Servidor            # servidor de chat TCP
java WebSocketServer     # en otra terminal: puente WebSocket (puerto 12346)

# Frontend
cd front
npm install
npx ng serve             # http://localhost:4200
```

Requisitos: JDK 11 o superior, Node.js y npm.

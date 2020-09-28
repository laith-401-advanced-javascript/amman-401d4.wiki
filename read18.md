# welcome to read 18 

![](https://socket.io/images/bidirectional-communication.png)

# Socket.io

Web Sockets (Links to an external site.)
It is a library which enables real-time and full duplex communication between the Client and the Web servers.
It uses the WebSocket protocol to provide the interface.
Generally, it is divided into two parts, each of which use WebSockets, but also provide additional functionality such as broadcasting, namespacing, and other means of segmenting connected clients into groups.

# Connections (Links to an external site.)

With TCP, you connect directly to a server with a keep-alive type of connection.
With Socket.io, you connect to a server over HTTP.
The session is “kept alive” through it’s internal use of the WebSocket Protocol, with session information being preserved.

# Messaging (Links to an external site.)

Standard node events are sent with emit() and received with on() … Socket.io uses the same methodology/terminology.
With Socket.io, the entire purpose is to have events shared between ‘disconnected’ participants. Through a mediator (server), clients connect, emit events, and respond to events from the server.

# WebSocket vs Socket.io (Links to an external site.)

WebSocket helps in real-time communication between the Client and the web server.
This protocol helps in transforming to cross-platform in a real time world between the server and the client.
This also enables the business around the world for real-time web application to enhance and to increase the feasibility.
The major advantage it stands over an HTTP connection that it provides full duplex communication.
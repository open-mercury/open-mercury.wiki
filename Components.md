# Components

Card - A card is single screen/operation. Each card is programmed independent of one another.
	Cards are written so that they do not have order dependent states/views. A card simply reflects the current state from the database.

Station - A station is a collection of cards. Stations are constructed dynamically from card modules.

Theme - A theme is a combination of CSS and images which control how a system works.

Database State - Network state for each of the controls in the system. State is mirrored between clients. State is stored as a JSON structure in memory on the server. It is occasionally written to a file for recovery purposes. Both the client and server have copies of the state database. When a client connects they receive a fully copy of the database. After joining, they receive only modification deltas (update or delete) which are transmitted to each client. When a client makes a change to its local database, the delta (update or delete) is transmitted to the server, where it is broadcasted to other clients. 

**Note:** When a local change is made should that be put in the local database immediately? Should it be sent to the server, causing the UI change to await for the confirmation from server?

Server - Written in C++. Connects to clients over TCP websockets. A python script runs an HTTP server which serves static assets. Server manages state, events, and replication.

Events - Instructions from server to client, “restart station” etc.
Replication - Real Time data transfer such as Sensors.

Client - The client is a single page page web application. It connects to the server through websockets. The client can run in modern browsers such as Firefox and Chrome. The client stores a local copy of the JSON database in memory.

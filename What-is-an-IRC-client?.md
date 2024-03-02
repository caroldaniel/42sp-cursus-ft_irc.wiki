## Different Clients

**mIRC**: mIRC is one of the most popular IRC clients for Windows. It provides a graphical user interface (GUI) for users to connect to IRC servers, join channels, and communicate with other users.

**HexChat**: HexChat is an open-source IRC client available for Windows, macOS, and Linux. It offers features such as customizable interface, support for multiple servers and channels, scripting, and more.

**irssi**: irssi is a text-based IRC client primarily used on Unix-like operating systems. It runs in a terminal window and is highly customizable through scripts and plugins.

**WeeChat**: WeeChat is a lightweight and extensible IRC client designed for Unix-like systems. It features a split-screen layout, scriptability, and support for various protocols, including IRC.

## What does the client do? What does the server? 

The client's responsibility in an IRC setup is to connect to an IRC server, interact with it based on user commands, and display received messages to the user. Here's how it works:

**Connection**: The client establishes a connection to an IRC server using the server's address and port number. This connection is typically made over TCP/IP.

**Authentication**: Once connected, the client may need to authenticate with the server using a password or other credentials, depending on the server's configuration.

**Joining Channels**: The user can join one or more IRC channels by sending a JOIN command to the server. Channels are virtual chat rooms where users can communicate with each other.

**Sending Messages**: The client allows the user to send messages to channels or other users using commands or text input. These messages are transmitted to the server, which then relays them to the intended recipients.

**Receiving Messages**: The client receives messages from the server, including chat messages from other users, server notifications, and system messages.

**Handling Commands**: The client interprets user input, which may include IRC commands, such as JOIN, PART, PRIVMSG, etc. It parses these commands and sends corresponding messages to the server.

**Displaying Output**: The client displays received messages and server responses to the user in a user-friendly format, typically within a chat window or interface.

In contrast, the server's responsibility is to manage client connections, handle communication between clients, enforce security policies, and maintain the integrity of the IRC network. It stores information about connected users, channels, and their states, and ensures that messages are routed correctly to their destinations. The server also enforces IRC protocol rules and may perform additional functions such as user authentication, channel moderation, and message logging.
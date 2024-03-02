**1. Understanding IRC Protocol:**

Study the IRC protocol specifications (RFC 1459 and RFC 2812). These documents define how the IRC protocol works, including message formats, commands, and server-client interactions.
Familiarize yourself with common IRC commands and their functionalities, such as JOIN, PART, PRIVMSG, etc.

**2. Design and Architecture:**

Define the architecture of your IRC server. Decide how you'll handle connections, channels, users, and messages.
Determine the data structures and algorithms needed to efficiently manage users and channels.

**3. Socket Programming:**

Learn about socket programming in C++. Understand how to create, bind, listen, accept, and manage sockets.
Implement socket communication for handling incoming connections from IRC clients.

**4. Concurrency and Multithreading:**

Study multithreading concepts in C++98. Learn about pthreads or other threading libraries available for your platform.
Implement concurrency mechanisms to handle multiple client connections concurrently.

**5. Parsing IRC Messages:**

Develop a parser to parse incoming IRC messages. Extract relevant information such as command, parameters, and sender.
Validate incoming messages according to the IRC protocol specifications.

**6. User Management:**

Implement user authentication and registration mechanisms.
Manage user states (online/offline), nicknames, and privileges.

**7. Channel Management:**

Implement channel creation, joining, and leaving functionality.
Manage channel properties, such as topic, modes, and participants.

**8. Message Routing:**

Develop logic to route messages between users and channels based on IRC commands.
Handle various message types, including private messages, channel messages, notices, etc.

**9. Error Handling and Logging:**

Implement error handling mechanisms to deal with unexpected situations gracefully.
Set up logging to record server activities, errors, and user actions for debugging and auditing purposes.

**10. Integration with Reference Client:**

Integrate your IRC server with the chosen reference client for testing and evaluation.
Ensure compatibility and proper functioning with the client's features and commands.
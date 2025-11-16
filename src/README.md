Java Swing Chat Application

This is a real-time chat application built with Java, featuring a client-server architecture and a "WhatsApp-clone" graphical user interface (GUI) made with Java Swing.

Features

Client-Server Architecture: Uses ServerSocket (Server) and Socket (Client) for communication.

Real-Time Messaging: Messages sent from one client are instantly broadcast to the other.

Custom UI: A "WhatsApp" style user interface built with Java Swing, including:

Custom green header with user icons.

Styled chat bubbles for sent and received messages.

Timestamps for each message.

Multi-Client Ready: The server is built to handle incoming connections. (Note: This version's server logic is simplified for one-to-one chat, but can be expanded).

Tech Stack

Java: Core application logic.

Java Swing: For the graphical user interface (GUI).

Java Sockets: For networking and real-time communication.

How to Run

Clone or download this repository.

Open the project in a Java IDE (like VS Code or NetBeans).

Make sure you have a Java JDK (version 11 or higher) installed.

Run the main method in Server.java first. This will launch the "Gajodhar" window.

Run the main method in Client.java. This will launch the "Bunty" window.

You can now send messages between the two windows!

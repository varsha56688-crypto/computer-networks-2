# Experiment 2: DNS-Based Client-Server Application Using Python

## About the Project

This experiment focuses on developing a DNS-based client-server application using Python socket programming.

The application allows a client to enter a domain name, such as google.com, and send it to the server. The server then finds the corresponding IP address using Python's built-in DNS resolver and sends the result back to the client.

This project helps in understanding how DNS resolution works and how two programs communicate using TCP sockets.

## Technologies Used

- Python 3
- Socket Programming
- TCP Protocol
- VS Code
- Windows Command Prompt

## Files Included

- **server.py** – Creates the server, accepts client requests and resolves domain names into IP addresses.
- **client.py** – Takes domain names as input and displays the IP address received from the server.
- **EXPERIMENT_2[CN].docx** – Contains the complete experiment documentation.

## How to Run

1. Download or clone the repository.
2. Open the project folder in VS Code.
3. Open two separate terminals.
4. Run the server using the following command:

   `python server.py`

5. Open the second terminal and run the client:

   `python client.py`

6. Enter a domain name when prompted, for example, `google.com`.
7. The server will process the request and return the corresponding IP address.

## Features

- Resolves domain names into IP addresses.
- Uses TCP socket communication.
- Establishes communication between client and server.
- Handles invalid domain names.
- Displays an error message if the server is not running.

## Learning Outcomes

Through this experiment, I learned the basics of DNS resolution, TCP communication and Python socket programming. I also understood how to create sockets, establish connections, exchange data between client and server, and handle connection errors.

## Conclusion

This experiment provided practical knowledge of DNS-based communication and helped me understand how domain names are converted into IP addresses through a client-server application using Python.

**Subject:** Computer Networks Laboratory  
**Experiment Number:** 02  
**Programming Language:** Python

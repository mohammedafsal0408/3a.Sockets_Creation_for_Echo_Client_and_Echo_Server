# 3a.CREATION FOR ECHO CLIENT AND ECHO SERVER USING TCP SOCKETS
# AIM
To write a python program for creating Echo Client and Echo Server using TCP
Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server .
4. Send and receive the message using the send function in socket.
## PROGRAM
## SERVER
```
import socket
server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(('localhost', 8000))
server.listen(1)
print("Echo Server is waiting...")
connection, address = server.accept()
print("Client connected:", address)

while True:
    message = connection.recv(1024).decode()

    if not message:
        break

    if message.lower() == "exit":
        print("Client disconnected.")
        break

    print("Received:", message)

    connection.sendall(message.encode())

connection.close()
server.close()

print("Echo Server closed.")
```
## CLIENT
```
import socket
client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(('localhost', 8000))

print("Connected to Echo Server")
print("Type exit to stop.")

while True:
    text = input("Client: ")

    client.sendall(text.encode())

    if text.lower() == "exit":
        break
    reply = client.recv(1024).decode()

    print("Server:", reply)

client.close()
```
## OUPUT
## SERVER
<img width="1917" height="1018" alt="image" src="https://github.com/user-attachments/assets/a8640d4b-70f9-43ea-8bc8-3afd06a7a129" />

## CLIENT
<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/e943341b-406c-4709-8b61-96e4d91e592f" />

## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.

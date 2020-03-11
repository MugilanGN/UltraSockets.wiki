# The Server

The Server object is the host computer. However, it is not really a "host" anymore due to the message routing that takes place under UltraSockets. While it is a server at a technical level, the user will not be able to tell the difference between it, and any other client.

# Functions

## server = Server(host,port,connections,name)

This will create the server object. 

Host will be the IP of the host. In this case the server is the host, so your own IP address will be entered as a string: "192.168.x.xxx" for example.

Port is the port on which communications will take place. It will be a number like 8000.

Connections is the number of connections supported by the server. It is the number of clients that can connect to the server. This must be exactly equal to the number of clients that will join - no more or no less.

Name is the name given to the server computer. This is just a string like "PC1" which is used to refer to the server

## server.send(name, message)

The name is the name of the recipient who the messsage is going to be sent to,

Message is the message itself which is going to be transmitted. It can be any data type

## server.get(num)

Num can be the number of messages that you want to retrieve from the Queue which contains all the messages recieved so far. If no messages are present, it returns None. It operates as First In, Last Out. It will return a list like so:

[ [ name_of_recipient , message , message_serial_number ] , [...] , ... ]

Num can also be "all" which will return a list of all the messages that have been recieved
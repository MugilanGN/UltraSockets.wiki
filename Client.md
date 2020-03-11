# The Client

This is the individual unit of the UltraSockets system. It is a computer which is connected to the communications network.

## client = Client(host,port,name)

Host will be the IP of the host/server. "192.168.x.xxx" for example.

Port is the port on which communications will take place. It will be a number like 8000.

Name is the name given to the client. This is just a string like "PC2" which is used to refer to the client when messages are sent.

## client.get(num)
Num can be the number of messages that you want to retrieve from the Queue which contains all the messages recieved so far. If no messages are present, it returns None. It operates as First In, Last Out. It will return a list like so:

[ [ name_of_recipient , message , message_serial_number ] , [...] , ... ]

Num can also be "all" which will return a list of all the messages that have been recieved

 Add a custom footer

## client.send(name, message)
The name is the name of the recipient who the messsage is going to be sent to,

Message is the message itself which is going to be transmitted. It can be any data type

## client.close()

It will temporarily close the thread which is used for recieving messages. This means the client can no longer recieve messages. One use case is when an intensive task is being performed, so the client wants to only have the main thread running to maximize efficiency

## client.open()

It will reopen the message collecting thread that has been closed. Now the client can recieve messages again.

## client.terminate()

This will permanently close the message recieving thread. It lets the client cleanly exit out of the network after they are done.
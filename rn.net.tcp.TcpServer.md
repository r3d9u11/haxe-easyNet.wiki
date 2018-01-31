# TcpServer
[Source](../blob/master/easyNet/rn/net/tcp/TcpServer.hx#L1)

## Properties
* started : [Bool](https://haxe.org/manual/types-bool.html)

## Events
* onClientBeforeConnect (client:[ITcpClient](../blob/master/easyNet/rn/net/tcp/ITcpClient.hx#L3)) : [Void](https://api.haxe.org/Void.html)
* onClientAfterConnect (clientGuid:[String](https://api.haxe.org/String.html)) : [Void](https://api.haxe.org/Void.html)
* onClientDisconnect (clientGuid:[String](https://api.haxe.org/String.html)) : [Void](https://api.haxe.org/Void.html)
* onClientData (clientGuid:[String](https://api.haxe.org/String.html), data:[Bytes](https://api.haxe.org/haxe/io/Bytes.html)) : [Void](https://api.haxe.org/Void.html)
* onClientText (clientGuid:[String](https://api.haxe.org/String.html), text:[String](https://api.haxe.org/String.html)) : [Void](https://api.haxe.org/Void.html)

## Service methods
* clientCheckingProc (client:[ITcpClient](../blob/master/easyNet/rn/net/tcp/ITcpClient.hx#L3)) : [Bool](https://haxe.org/manual/types-bool.html)

## Initialization methods
* new (?tcpListener:[TcpSocket](rn.net.tcp.TcpSocket#tcpsocket), ?inputBufferSize:[Int](https://api.haxe.org/Int.html))
* start (host:[Host](https://api.haxe.org/sys/net/Host.html), port:[Int](https://api.haxe.org/Int.html), ?clientsAutochecking:[Bool](https://haxe.org/manual/types-bool.html)) : [Bool](https://haxe.org/manual/types-bool.html)
* stop () : [Void](https://api.haxe.org/Void.html)

## Connection methods
* disconnectAll () : [Void](https://api.haxe.org/Void.html)
* disconnect (clientGuid:[String](https://api.haxe.org/String.html)) : [Void](https://api.haxe.org/Void.html)

## Data sending methods
* sendData (clientGuid:[String](https://api.haxe.org/String.html), data:[Bytes](https://api.haxe.org/haxe/io/Bytes.html)) : [Bool](https://haxe.org/manual/types-bool.html)
* sendText (clientGuid:[String](https://api.haxe.org/String.html), text:[String](https://api.haxe.org/String.html)) : [Bool](https://haxe.org/manual/types-bool.html)
* sendTextLine (clientGuid:[String](https://api.haxe.org/String.html), text:[String](https://api.haxe.org/String.html)) : [Bool](https://haxe.org/manual/types-bool.html)
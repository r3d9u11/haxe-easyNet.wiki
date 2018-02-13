# TcpClient
[Source](../blob/master/easyNet/rn/net/tcp/TcpClient.hx#L1)

## Properties
* connected : [Bool](https://haxe.org/manual/types-bool.html)

## Initialization methods
* new (?tcpSocket:[TcpSocket](rn.net.tcp.TcpSocket#tcpsocket), ?inputBufferSize:[Int](https://api.haxe.org/Int.html))

## Connection methods
* connect (host:[Host](https://api.haxe.org/sys/net/Host.html), port:[Int](https://api.haxe.org/Int.html))
* reconnect () : [Bool](https://haxe.org/manual/types-bool.html)
* disconnect () : [Void](https://api.haxe.org/Void.html)

## Data sending methods
* sendByte (data:[Int](https://api.haxe.org/Int.html)) : [Bool](https://haxe.org/manual/types-bool.html)
* sendData (data:[Bytes](https://api.haxe.org/haxe/io/Bytes.html)) : [Bool](https://haxe.org/manual/types-bool.html)
* sendText (text:[String](https://api.haxe.org/String.html)) : [Bool](https://haxe.org/manual/types-bool.html)
* sendTextLine (text:[String](https://api.haxe.org/String.html)) : [Bool](https://haxe.org/manual/types-bool.html)

## Data reading methods
* readData (notEmpty:[Bool](https://haxe.org/manual/types-bool.html) = true, readLine:[Bool](https://haxe.org/manual/types-bool.html) = false) : [Bytes](https://api.haxe.org/haxe/io/Bytes.html)
* readText (notEmpty:[Bool](https://haxe.org/manual/types-bool.html) = true, readLine:[Bool](https://haxe.org/manual/types-bool.html) = false) : [String](https://api.haxe.org/String.html)
# TcpSocket
[Source](../blob/master/easyNet/rn/net/tcp/TcpSocket.hx#L1)

## Properties
* inputBufferSize : [Int](https://api.haxe.org/Int.html)
* dataStream : NetworkStream
* endPo[Int](https://api.haxe.org/Int.html) : EndPo[Int](https://api.haxe.org/Int.html)
* connected : [Bool](https://haxe.org/manual/types-bool.html)
* connectTimeout : [Float](https://api.haxe.org/Float.html)
* dataTransferTimeout : [Float](https://api.haxe.org/Float.html)

## Initialization methods
* new (?[Socket](https://api.haxe.org/sys/net/Socket.html):[Socket](https://api.haxe.org/sys/net/Socket.html), ?inputBufferSize:[Int](https://api.haxe.org/Int.html))

## Connection methods
* accept () : TcpSocket
* bind ([Host](https://api.haxe.org/sys/net/Host.html):[Host](https://api.haxe.org/sys/net/Host.html), port:[Int](https://api.haxe.org/Int.html), ?count:[Int](https://api.haxe.org/Int.html)) : [Bool](https://haxe.org/manual/types-bool.html)
* rebind (?count:[Int](https://api.haxe.org/Int.html)) : [Bool](https://haxe.org/manual/types-bool.html)
* connect ([Host](https://api.haxe.org/sys/net/Host.html):[Host](https://api.haxe.org/sys/net/Host.html), port:[Int](https://api.haxe.org/Int.html)) : [Bool](https://haxe.org/manual/types-bool.html)
* reconnect () : [Bool](https://haxe.org/manual/types-bool.html)
* close () : [Void](https://api.haxe.org/Void.html)
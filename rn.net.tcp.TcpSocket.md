# TcpSocket
[Source](../blob/master/easyNet/rn/net/tcp/TcpSocket.hx#L1)

## Properties
* inputBufferSize : Int
* dataStream : NetworkStream
* endPoint : EndPoint
* connected : Bool
* connectTimeout : Float
* dataTransferTimeout : Float

## Initialization methods
* new (?socket:Socket, ?inputBufferSize:Int)

## Connection methods
* accept () : TcpSocket
* bind (host:Host, port:Int, ?count:Int) : Bool
* rebind (?count:Int) : Bool
* connect (host:Host, port:Int) : Bool
* reconnect () : Bool
* close () : Void
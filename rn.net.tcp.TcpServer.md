# TcpServer
[Source](../blob/master/easyNet/rn/net/tcp/TcpServer.hx#L1)

## Properties
* started : Bool

## Events
* onClientBeforeConnect (client:ITcpClient) : Void
* onClientAfterConnect (clientGuid:String) : Void
* onClientDisconnect (clientGuid:String) : Void
* onClientData (clientGuid:String, data:haxe.io.Bytes) : Void
* onClientText (clientGuid:String, text:String) : Void

## Service methods
* clientCheckingProc (client:ITcpClient) : Bool

## Initialization methods
* new (?tcpListener:TcpSocket, ?inputBufferSize:Int)
* start (host:sys.net.Host, port:Int, ?clientsAutochecking:Bool) : Bool
* stop () : Void

## Connection methods
* disconnectAll () : Void
* disconnect (clientGuid:String) : Void

## Data sending methods
* sendData (clientGuid:String, data:Bytes) : Bool
* sendText (clientGuid:String, text:String) : Bool
* sendTextLine (clientGuid:String, text:String) : Bool
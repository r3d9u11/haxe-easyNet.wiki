# TcpClient
[Source](../blob/master/easyNet/rn/net/tcp/TcpClient.hx#L1)

## Properties
* connected : Bool

## Initialization methods
* new (?tcpSocket:TcpSocket, ?inputBufferSize:Int)

## Connection methods
* connect (host:Host, port:Int)
* reconnect ()
* disconnect ()

## Data sending methods
* sendByte (data:Int)
* sendData (data:Bytes)
* sendText (text:String)
* sendTextLine (text:String)

## Data reading methods
* readData (notEmpty:Bool = true, readLine:Bool = false) : haxe.io.Bytes
* readText (notEmpty:Bool = true, readLine:Bool = false) : String
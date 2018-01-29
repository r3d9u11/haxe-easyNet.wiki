# TelnetClient
* Properties
  * connected : Bool
  * telnetControlChar : String
  * telnetLogin : String
  * telnetPassword : String
* Service methods
  * telnetLoginProc () : Bool
  * telnetCheckingProc () : Bool
* Initialization methods
  * new (?tcpSocket:TcpSocket, ?inputBufferSize:Int)
* Connection methods
  * connect (host:Host, port:Int)
  * reconnect ()
  * disconnect ()
* Data sending methods
  * sendData (data:Bytes)
  * sendText (text:String)
  * sendTextLine (text:String)
* Data reading methods
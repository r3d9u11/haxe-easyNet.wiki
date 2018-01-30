# NetworkStream
[Source](../blob/master/easyNet/rn/net/io/NetworkStream.hx#L1)

## Properties
* canRead : Bool
* canWrite : Bool
* length : Int
* dataAvailable : Bool

## Initialization methods
* new (?inputBufferSize:Int)
* setStream (inputStream:Input, outputStream:Output) : Void
* setSocketStream (socket:sys.net.Socket) : Void
* close

## Data reading methods
* refill (force:Bool = false) : Void
* readByte () : Int (-1 if can't be read)

## Data writing methods
* writeByte (data:Int) : Bool
* write (data:Bytes) : Bool
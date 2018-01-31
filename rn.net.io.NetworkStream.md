# NetworkStream
[Source](../blob/master/easyNet/rn/net/io/NetworkStream.hx#L1)

## Properties
* canRead : [Bool](https://haxe.org/manual/types-bool.html)
* canWrite : [Bool](https://haxe.org/manual/types-bool.html)
* length : [Int](https://api.haxe.org/Int.html)
* dataAvailable : [Bool](https://haxe.org/manual/types-bool.html)

## Initialization methods
* new (?inputBufferSize:[Int](https://api.haxe.org/Int.html))
* setStream (inputStream:Input, outputStream:Output) : [Void](https://api.haxe.org/Void.html)
* setSocketStream (socket:sys.net.Socket) : [Void](https://api.haxe.org/Void.html)
* close () : [Void](https://api.haxe.org/Void.html)

## Data reading methods
* refill (force:[Bool](https://haxe.org/manual/types-bool.html) = false) : [Void](https://api.haxe.org/Void.html)
* readByte () : [Int](https://api.haxe.org/Int.html) (-1 if can't be read)

## Data writing methods
* writeByte (data:[Int](https://api.haxe.org/Int.html)) : [Bool](https://haxe.org/manual/types-bool.html)
* write (data:[Bytes](https://api.haxe.org/haxe/io/Bytes.html)) : [Bool](https://haxe.org/manual/types-bool.html)
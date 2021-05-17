> **Creating a stream and sending it to a player:**
```javascript
   const stream = new VCMPStream();
   stream.writeString("lalaya");
   stream.writeFloat(5.9);
   stream.writeInt(51);
   stream.writeByte(3);
   stream.send(player);
```
> **Reading a stream sent from the client:**
```javascript
function onClientScriptData(player, stream) {
    let str = stream.readString();
    let flt = stream.readFloat();
    let int = stream.readInt();
    let byte = stream.readByte();
}
```
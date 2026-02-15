Static class for building MeshCore command packets to send to the companion radio.

All methods return byte arrays ready for COBS framing and transmission.

```csharp
public static class PacketBuilder
```

## Methods

### AppStart

Builds an AppStart packet to initialize the companion session.

```csharp
public static byte[] AppStart(string appName = "MeshCore", byte targetVersion = 3)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| appName | `string` | Application name (up to 32 chars) |
| targetVersion | `byte` | Protocol version (default: 3) |

### DeviceQuery

Builds a DeviceQuery packet to get firmware/model info.

```csharp
public static byte[] DeviceQuery(byte targetVersion = 3)
```

### SendMsg

Builds a packet to send a text message to a contact.

```csharp
public static byte[] SendMsg(
    byte[] pubKeyPrefix,
    string text,
    TextType type = TextType.Plain,
    uint? timestamp = null)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| pubKeyPrefix | `byte[]` | 6-byte public key prefix of recipient |
| text | `string` | Message text |
| type | `TextType` | Message type (Plain, Signed, etc.) |
| timestamp | `uint?` | Optional timestamp (defaults to now) |

### SendMsgRaw

Builds a packet to send raw bytes as a message.

```csharp
public static byte[] SendMsgRaw(
    byte[] pubKeyPrefix,
    byte[] data,
    TextType type = TextType.Plain,
    uint? timestamp = null)
```

### SendChannelMsg

Builds a packet to send a channel message.

```csharp
public static byte[] SendChannelMsg(
    byte channelIdx,
    string text,
    TextType type = TextType.Plain,
    uint? timestamp = null)
```

### SendAdvert

Builds a packet to broadcast an advertisement.

```csharp
public static byte[] SendAdvert { get; }
```

### GetMsg

Builds a packet to retrieve the next pending message.

```csharp
public static byte[] GetMsg { get; }
```

### GetContacts

Builds a packet to retrieve contacts.

```csharp
public static byte[] GetContacts(uint filterFlags = 0)
```

### UpdateContact

Builds a packet to add or update a contact.

```csharp
public static byte[] UpdateContact(
    byte[] pubKeyPrefix,
    string name,
    ContactType type,
    byte flags = 0)
```

### RemoveContact

Builds a packet to remove a contact.

```csharp
public static byte[] RemoveContact(byte[] pubKeyPrefix)
```

### GetChannel

Builds a packet to get channel configuration.

```csharp
public static byte[] GetChannel(byte channelIdx)
```

### SetChannel (with PSK bytes)

Builds a packet to configure a channel with raw PSK.

```csharp
public static byte[] SetChannel(byte channelIdx, string name, byte[] psk)
```

### SetChannel (with PSK string)

Builds a packet to configure a channel with string PSK.

```csharp
public static byte[] SetChannel(byte channelIdx, string name, string psk)
```

### GetBattery

Builds a packet to get battery status.

```csharp
public static byte[] GetBattery { get; }
```

### SetName

Builds a packet to set the device name.

```csharp
public static byte[] SetName(string name)
```

### SetCoords

Builds a packet to set GPS coordinates.

```csharp
public static byte[] SetCoords(double lat, double lon)
```

### SetTxPower

Builds a packet to set transmission power.

```csharp
public static byte[] SetTxPower(sbyte dbm)
```

### SetTime

Builds a packet to set device time.

```csharp
public static byte[] SetTime(uint unixTime)
```

### SetTimeNow

Builds a packet to set device time to current system time.

```csharp
public static byte[] SetTimeNow { get; }
```

### GetTime

Builds a packet to get device time.

```csharp
public static byte[] GetTime { get; }
```

### Reboot

Builds a packet to reboot the device.

```csharp
public static byte[] Reboot { get; }
```

### FactoryReset

Builds a packet to factory reset the device.

```csharp
public static byte[] FactoryReset { get; }
```

## Example

```csharp
using MeshCS;
using System.IO.Ports;

// Low-level usage example
var port = new SerialPort("COM3", 115200);
port.Open();

// Build and send AppStart packet
var packet = PacketBuilder.AppStart("MyApp");
var framed = CobsEncode(packet); // You need COBS encoding
port.Write(framed, 0, framed.Length);

// Build and send a message
var msgPacket = PacketBuilder.SendMsg(
    new byte[] { 0x01, 0x02, 0x03, 0x04, 0x05, 0x06 },
    "Hello!"
);
var framedMsg = CobsEncode(msgPacket);
port.Write(framedMsg, 0, framedMsg.Length);
```

## See Also

- [MeshRadio](MeshRadio) - High-level API (recommended)
- [PacketParser](PacketParser) - Parse response packets
- [Command](API-Reference#command-enum) - Command code enum

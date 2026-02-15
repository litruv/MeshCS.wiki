Static class for parsing MeshCore response packets received from the companion radio.

```csharp
public static class PacketParser
```

## Code Detection Methods

### GetCode

Gets the response code byte from a packet.

```csharp
public static byte GetCode(ReadOnlySpan<byte> packet)
```

### GetBaseCode

Gets the base response code (without flags).

```csharp
public static byte GetBaseCode(ReadOnlySpan<byte> packet)
```

### IsPush

Checks if packet is a push notification (unsolicited message).

```csharp
public static bool IsPush(ReadOnlySpan<byte> packet)
```

### IsOk

Checks if packet indicates success.

```csharp
public static bool IsOk(ReadOnlySpan<byte> packet)
```

### IsError

Checks if packet indicates an error.

```csharp
public static bool IsError(ReadOnlySpan<byte> packet)
```

### IsSent

Checks if packet confirms a message was sent.

```csharp
public static bool IsSent(ReadOnlySpan<byte> packet)
```

### IsMessageWaiting

Checks if packet indicates messages are waiting.

```csharp
public static bool IsMessageWaiting(ReadOnlySpan<byte> packet)
```

### IsNoMoreMessages

Checks if packet indicates no more messages.

```csharp
public static bool IsNoMoreMessages(ReadOnlySpan<byte> packet)
```

## Parse Methods

### ParseSelfInfo

Parses device self-information from AppStart response.

```csharp
public static SelfInfo? ParseSelfInfo(ReadOnlySpan<byte> packet)
```

**Returns:** [SelfInfo](API-Reference#selfinfo) or null if invalid.

### ParseDeviceInfo

Parses firmware/model information from DeviceQuery response.

```csharp
public static DeviceInfo? ParseDeviceInfo(ReadOnlySpan<byte> packet)
```

**Returns:** [DeviceInfo](API-Reference#deviceinfo) or null if invalid.

### ParseContact

Parses a contact entry from GetContacts response.

```csharp
public static Contact? ParseContact(ReadOnlySpan<byte> packet)
```

**Returns:** [Contact](API-Reference#contact) or null if invalid.

### ParseDirectMessage

Parses a direct message from GetMsg or push notification.

```csharp
public static DirectMessage? ParseDirectMessage(ReadOnlySpan<byte> packet)
```

**Returns:** [DirectMessage](API-Reference#directmessage) or null if invalid.

### ParseChannelMessage

Parses a channel message from push notification.

```csharp
public static ChannelMessage? ParseChannelMessage(ReadOnlySpan<byte> packet)
```

**Returns:** [ChannelMessage](API-Reference#channelmessage) or null if invalid.

### ParseAdvert

Parses an advertisement from push notification.

```csharp
public static Advert? ParseAdvert(ReadOnlySpan<byte> packet)
```

**Returns:** [Advert](API-Reference#advert) or null if invalid.

### ParseChannelInfo

Parses channel configuration from GetChannel response.

```csharp
public static Channel? ParseChannelInfo(ReadOnlySpan<byte> packet)
```

**Returns:** [Channel](API-Reference#channel) or null if invalid.

### ParseBatteryInfo

Parses battery status from GetBattery response.

```csharp
public static BatteryInfo? ParseBatteryInfo(ReadOnlySpan<byte> packet)
```

**Returns:** [BatteryInfo](API-Reference#batteryinfo) or null if invalid.

### ParseTime

Parses device time from GetTime response.

```csharp
public static DateTime? ParseTime(ReadOnlySpan<byte> packet)
```

**Returns:** `DateTime` or null if invalid.

## Example

```csharp
using MeshCS;

// Low-level packet parsing example
byte[] receivedData = /* from serial port */;

// Check packet type
if (PacketParser.IsPush(receivedData))
{
    var baseCode = PacketParser.GetBaseCode(receivedData);
    
    if (baseCode == (byte)Push.NewMsg)
    {
        var msg = PacketParser.ParseDirectMessage(receivedData);
        if (msg != null)
        {
            Console.WriteLine($"Message from {msg.PubKeyPrefix}: {msg.Text}");
        }
    }
    else if (baseCode == (byte)Push.Advert)
    {
        var advert = PacketParser.ParseAdvert(receivedData);
        if (advert != null)
        {
            Console.WriteLine($"Advert from {advert.Name}");
        }
    }
}
else if (PacketParser.IsOk(receivedData))
{
    Console.WriteLine("Command succeeded");
}
else if (PacketParser.IsError(receivedData))
{
    Console.WriteLine("Command failed");
}
```

## See Also

- [MeshRadio](MeshRadio) - High-level API (recommended)
- [PacketBuilder](PacketBuilder) - Build command packets
- [Response](API-Reference#response-enum) - Response code enum
- [Push](API-Reference#push-enum) - Push notification enum

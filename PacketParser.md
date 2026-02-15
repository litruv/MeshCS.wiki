Static class for parsing MeshCore response packets received from the companion radio.

```csharp
public static class PacketParser
```

---

## Table of Contents

<table>
<tr>
<td valign="top">

### 🔍 Code Detection
- [GetCode](#getcode)
- [GetBaseCode](#getbasecode)
- [IsPush](#ispush)
- [IsOk](#isok)
- [IsError](#iserror)
- [IsSent](#issent)
- [IsMessageWaiting](#ismessagewaiting)
- [IsNoMoreMessages](#isnomoremessages)

</td>
<td valign="top">

### ⚙️ Parse Methods
- [ParseSelfInfo](#parseselfinfo)
- [ParseDeviceInfo](#parsedeviceinfo)
- [ParseContact](#parsecontact)
- [ParseDirectMessage](#parsedirectmessage)
- [ParseChannelMessage](#parsechannelmessage)
- [ParseAdvert](#parseadvert)
- [ParseChannelInfo](#parsechannelinfo)
- [ParseBatteryInfo](#parsebatteryinfo)
- [ParseTime](#parsetime)

</td>
</tr>
</table>

---

## Code Detection Methods

### GetCode

`static`

```csharp
public static byte GetCode(ReadOnlySpan<byte> packet)
```

Gets the response code byte from a packet.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** `byte` - The response/push code.

---

### GetBaseCode

`static`

```csharp
public static byte GetBaseCode(ReadOnlySpan<byte> packet)
```

Gets the base response code (without flags).

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** `byte` - Base code value.

---

### IsPush

`static`

```csharp
public static bool IsPush(ReadOnlySpan<byte> packet)
```

Checks if packet is a push notification (unsolicited message).

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** `bool` - `true` if push notification.

---

### IsOk

`static`

```csharp
public static bool IsOk(ReadOnlySpan<byte> packet)
```

Checks if packet indicates success.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** `bool` - `true` if OK response.

---

### IsError

`static`

```csharp
public static bool IsError(ReadOnlySpan<byte> packet)
```

Checks if packet indicates an error.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** `bool` - `true` if error response.

---

### IsSent

`static`

```csharp
public static bool IsSent(ReadOnlySpan<byte> packet)
```

Checks if packet confirms a message was sent.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** `bool` - `true` if sent confirmation.

---

### IsMessageWaiting

`static`

```csharp
public static bool IsMessageWaiting(ReadOnlySpan<byte> packet)
```

Checks if packet indicates messages are waiting.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** `bool` - `true` if messages pending.

---

### IsNoMoreMessages

`static`

```csharp
public static bool IsNoMoreMessages(ReadOnlySpan<byte> packet)
```

Checks if packet indicates no more messages.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** `bool` - `true` if queue empty.

---

## Parse Methods

### ParseSelfInfo

`static`

```csharp
public static SelfInfo? ParseSelfInfo(ReadOnlySpan<byte> packet)
```

Parses device self-information from AppStart response.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** [SelfInfo](API-Reference#selfinfo) or `null` if invalid.

---

### ParseDeviceInfo

`static`

```csharp
public static DeviceInfo? ParseDeviceInfo(ReadOnlySpan<byte> packet)
```

Parses firmware/model information from DeviceQuery response.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** [DeviceInfo](API-Reference#deviceinfo) or `null` if invalid.

---

### ParseContact

`static`

```csharp
public static Contact? ParseContact(ReadOnlySpan<byte> packet)
```

Parses a contact entry from GetContacts response.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** [Contact](API-Reference#contact) or `null` if invalid.

---

### ParseDirectMessage

`static`

```csharp
public static DirectMessage? ParseDirectMessage(ReadOnlySpan<byte> packet)
```

Parses a direct message from GetMsg or push notification.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** [DirectMessage](API-Reference#directmessage) or `null` if invalid.

---

### ParseChannelMessage

`static`

```csharp
public static ChannelMessage? ParseChannelMessage(ReadOnlySpan<byte> packet)
```

Parses a channel message from push notification.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** [ChannelMessage](API-Reference#channelmessage) or `null` if invalid.

---

### ParseAdvert

`static`

```csharp
public static Advert? ParseAdvert(ReadOnlySpan<byte> packet)
```

Parses an advertisement from push notification.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** [Advert](API-Reference#advert) or `null` if invalid.

---

### ParseChannelInfo

`static`

```csharp
public static Channel? ParseChannelInfo(ReadOnlySpan<byte> packet)
```

Parses channel configuration from GetChannel response.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** [Channel](API-Reference#channel) or `null` if invalid.

---

### ParseBatteryInfo

`static`

```csharp
public static BatteryInfo? ParseBatteryInfo(ReadOnlySpan<byte> packet)
```

Parses battery status from GetBattery response.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** [BatteryInfo](API-Reference#batteryinfo) or `null` if invalid.

---

### ParseTime

`static`

```csharp
public static DateTime? ParseTime(ReadOnlySpan<byte> packet)
```

Parses device time from GetTime response.

| Parameter | Type | Description |
|-----------|------|-------------|
| packet | `ReadOnlySpan<byte>` | Raw packet data |

**Returns:** `DateTime` or `null` if invalid.

---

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

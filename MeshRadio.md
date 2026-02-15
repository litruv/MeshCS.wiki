High-level async API for communicating with a MeshCore companion radio.

Handles COBS framing, command/response correlation, and event dispatching.

```csharp
public sealed class MeshRadio : IDisposable
```

---

## Table of Contents

<table>
<tr>
<td valign="top">

### 🔧 Properties
- [Self](#self)
- [Device](#device)
- [IsConnected](#isconnected)
- [VerboseLogging](#verboselogging)
- [PendingMessageCount](#pendingmessagecount)
- [PendingChannelMessageCount](#pendingchannelmessagecount)

</td>
<td valign="top">

### ⚙️ Methods
- [ConnectFirstAsync](#connectfirstasync)
- [FindFirstDeviceAsync](#findfirstdeviceasync)
- [ScanAllPortsAsync](#scanallportsasync)
- [ScanPortAsync](#scanportasync)
- [GetAvailablePorts](#getavailableports)
- [ConnectAsync](#connectasync)
- [Disconnect](#disconnect)
- [SendMessageAsync](#sendmessageasync)
- [SendMessageRawAsync](#sendmessagerawasync)
- [SendChannelMessageAsync](#sendchannelmessageasync)
- [SendAdvertAsync](#sendadvertasync)
- [GetContactsAsync](#getcontactsasync)
- [AddContactAsync](#addcontactasync)
- [RemoveContactAsync](#removecontactasync)
- [GetChannelAsync](#getchannelasync)
- [SetChannelAsync](#setchannelasync)
- [GetBatteryAsync](#getbatteryasync)
- [DeviceQueryAsync](#devicequeryasync)
- [SetNameAsync](#setnameasync)
- [SetCoordsAsync](#setcoordsasync)
- [SetTxPowerAsync](#settxpowerasync)
- [SetTimeAsync](#settimeasync)
- [GetTimeAsync](#gettimeasync)
- [RebootAsync](#rebootasync)
- [FactoryResetAsync](#factoryresetasync)
- [GetNextMessageAsync](#getnextmessageasync)
- [TryDequeueMessage](#trydequeueemessage)
- [TryDequeueChannelMessage](#trydequeuechannelmessage)
- [Dispose](#dispose)

</td>
<td valign="top">

### 🎯 Events
- [Connected](#connected)
- [Disconnected](#disconnected)
- [DirectMessageReceived](#directmessagereceived)
- [ChannelMessageReceived](#channelmessagereceived)
- [AdvertReceived](#advertreceived)
- [MessageWaiting](#messagewaiting)
- [ErrorOccurred](#erroroccurred)
- [PacketSent](#packetsent)
- [PacketReceived](#packetreceived)
- [RawDataReceived](#rawdatareceived)

</td>
</tr>
</table>

---

## Constructor

```csharp
public MeshRadio(string portName, int baudRate = 115200)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| portName | `string` | Serial port name (e.g., "COM3") |
| baudRate | `int` | Baud rate (default: 115200) |

---

## Properties

### Self

`readonly`

**Self** : [SelfInfo](API-Reference#selfinfo)?

Device self-information (populated after connect).

---

### Device

`readonly`

**Device** : [DeviceInfo](API-Reference#deviceinfo)?

Firmware and model information (populated after DeviceQueryAsync).

---

### IsConnected

`readonly`

**IsConnected** : bool

Whether currently connected to the device.

---

### VerboseLogging

**VerboseLogging** : bool

Enable detailed logging to console for debugging.

---

### PendingMessageCount

`readonly`

**PendingMessageCount** : int

Number of queued direct messages waiting to be processed.

---

### PendingChannelMessageCount

`readonly`

**PendingChannelMessageCount** : int

Number of queued channel messages waiting to be processed.

---

## Methods

### ConnectFirstAsync

`static`

```csharp
public static Task<MeshRadio?> ConnectFirstAsync(
    string? preferredPort = null,
    int timeout = 2000,
    int baudRate = 115200,
    bool verbose = false,
    CancellationToken ct = default)
```

Scans all ports and connects to the first MeshCore device found.

**Returns:** `MeshRadio` instance or `null` if no device found.

---

### FindFirstDeviceAsync

`static`

```csharp
public static Task<ScanResult?> FindFirstDeviceAsync(
    int timeout = 2000,
    int baudRate = 115200,
    bool verbose = false,
    CancellationToken ct = default)
```

Scans ports and returns info about the first device found without connecting.

**Returns:** [ScanResult](API-Reference#scanresult) or `null`.

---

### ScanAllPortsAsync

`static`

```csharp
public static Task<List<ScanResult>> ScanAllPortsAsync(
    int timeout = 2000,
    int baudRate = 115200,
    bool verbose = false,
    CancellationToken ct = default)
```

Scans all serial ports for MeshCore devices.

**Returns:** List of [ScanResult](API-Reference#scanresult).

---

### ScanPortAsync

`static`

```csharp
public static Task<ScanResult?> ScanPortAsync(
    string portName,
    int timeout = 2000,
    int baudRate = 115200,
    bool verbose = false,
    CancellationToken ct = default)
```

Scans a specific port for a MeshCore device.

---

### GetAvailablePorts

`static`

```csharp
public static string[] GetAvailablePorts()
```

Returns all available serial port names.

---

### ConnectAsync

```csharp
public Task ConnectAsync(string? preferredPort = null, CancellationToken ct = default)
```

Opens connection and retrieves device info.

---

### Disconnect

```csharp
public void Disconnect()
```

Closes the serial connection.

---

### SendMessageAsync

```csharp
public Task<bool> SendMessageAsync(
    byte[] pubKeyPrefix,
    string text,
    TextType type = TextType.Plain,
    CancellationToken ct = default)
```

Sends a text message to a contact.

| Parameter | Type | Description |
|-----------|------|-------------|
| pubKeyPrefix | `byte[]` | 6-byte public key prefix of recipient |
| text | `string` | Message text |
| type | [TextType](API-Reference#texttype-enum) | Message type |

**Returns:** `true` if sent successfully.

---

### SendMessageRawAsync

```csharp
public Task<bool> SendMessageRawAsync(
    byte[] pubKeyPrefix,
    byte[] data,
    TextType type = TextType.Plain,
    CancellationToken ct = default)
```

Sends raw bytes as a message.

---

### SendChannelMessageAsync

```csharp
public Task<bool> SendChannelMessageAsync(
    byte channelIdx,
    string text,
    CancellationToken ct = default)
```

Sends a message to a channel.

---

### SendAdvertAsync

```csharp
public Task<bool> SendAdvertAsync(CancellationToken ct = default)
```

Broadcasts an advertisement packet.

---

### GetContactsAsync

```csharp
public Task<List<Contact>> GetContactsAsync(
    uint filterFlags = 0,
    CancellationToken ct = default)
```

Retrieves all contacts from the device.

**Returns:** List of [Contact](API-Reference#contact).

---

### AddContactAsync

```csharp
public Task<bool> AddContactAsync(
    byte[] pubKeyPrefix,
    string name,
    ContactType type = ContactType.Known,
    CancellationToken ct = default)
```

Adds a new contact.

---

### RemoveContactAsync

```csharp
public Task<bool> RemoveContactAsync(
    byte[] pubKeyPrefix,
    CancellationToken ct = default)
```

Removes a contact.

---

### GetChannelAsync

```csharp
public Task<Channel?> GetChannelAsync(
    byte channelIdx,
    CancellationToken ct = default)
```

Gets channel configuration.

**Returns:** [Channel](API-Reference#channel) or `null`.

---

### SetChannelAsync

```csharp
public Task<bool> SetChannelAsync(
    byte channelIdx,
    string name,
    byte[]? psk = null,
    CancellationToken ct = default)
```

Configures a channel.

---

### GetBatteryAsync

```csharp
public Task<BatteryInfo?> GetBatteryAsync(CancellationToken ct = default)
```

Gets battery status.

**Returns:** [BatteryInfo](API-Reference#batteryinfo) or `null`.

---

### DeviceQueryAsync

```csharp
public Task<DeviceInfo?> DeviceQueryAsync(CancellationToken ct = default)
```

Queries firmware/model information.

**Returns:** [DeviceInfo](API-Reference#deviceinfo) or `null`.

---

### SetNameAsync

```csharp
public Task<bool> SetNameAsync(string name, CancellationToken ct = default)
```

Sets the device's advertised name.

---

### SetCoordsAsync

```csharp
public Task<bool> SetCoordsAsync(double lat, double lon, CancellationToken ct = default)
```

Sets GPS coordinates.

---

### SetTxPowerAsync

```csharp
public Task<bool> SetTxPowerAsync(sbyte dbm, CancellationToken ct = default)
```

Sets transmission power in dBm.

---

### SetTimeAsync

```csharp
public Task<bool> SetTimeAsync(CancellationToken ct = default)
```

Syncs device time to system time.

---

### GetTimeAsync

```csharp
public Task<DateTime?> GetTimeAsync(CancellationToken ct = default)
```

Gets device time.

---

### RebootAsync

```csharp
public Task<bool> RebootAsync(CancellationToken ct = default)
```

Reboots the device.

---

### FactoryResetAsync

```csharp
public Task<bool> FactoryResetAsync(CancellationToken ct = default)
```

Factory resets the device.

---

### GetNextMessageAsync

```csharp
public Task<DirectMessage?> GetNextMessageAsync(CancellationToken ct = default)
```

Waits for and returns the next direct message.

**Returns:** [DirectMessage](API-Reference#directmessage) or `null`.

---

### TryDequeueMessage

```csharp
public bool TryDequeueMessage(out DirectMessage? msg)
```

Tries to dequeue a direct message without waiting.

---

### TryDequeueChannelMessage

```csharp
public bool TryDequeueChannelMessage(out ChannelMessage? msg)
```

Tries to dequeue a channel message without waiting.

---

### Dispose

```csharp
public void Dispose()
```

Disposes resources and closes connection.

**Implements:** IDisposable

---

## Events

### Connected

```csharp
public event Action<SelfInfo>? Connected
```

Fired when successfully connected to the device.

---

### Disconnected

```csharp
public event Action? Disconnected
```

Fired when disconnected from the device.

---

### DirectMessageReceived

```csharp
public event Action<DirectMessage>? DirectMessageReceived
```

Fired when a direct message arrives.

---

### ChannelMessageReceived

```csharp
public event Action<ChannelMessage>? ChannelMessageReceived
```

Fired when a channel message arrives.

---

### AdvertReceived

```csharp
public event Action<Advert>? AdvertReceived
```

Fired when an advertisement is received.

---

### MessageWaiting

```csharp
public event Action<int>? MessageWaiting
```

Fired when pending message count changes.

---

### ErrorOccurred

```csharp
public event Action<Exception>? ErrorOccurred
```

Fired on errors.

---

### PacketSent

```csharp
public event Action<byte[]>? PacketSent
```

Fired when a packet is sent (debug).

---

### PacketReceived

```csharp
public event Action<byte[]>? PacketReceived
```

Fired when a packet is received (debug).

---

### RawDataReceived

```csharp
public event Action<byte[]>? RawDataReceived
```

Fired on raw serial data (debug).

---

## Example

```csharp
using MeshCS;

// Connect to first available device
var radio = await MeshRadio.ConnectFirstAsync(verbose: true);
if (radio == null) return;

// Subscribe to events
radio.DirectMessageReceived += (msg) =>
{
    Console.WriteLine($"From {msg.PubKeyPrefix}: {msg.Text}");
};

// Send a message
var contacts = await radio.GetContactsAsync();
if (contacts.Count > 0)
{
    await radio.SendMessageAsync(contacts[0].PublicKeyPrefix, "Hello!");
}

// Cleanup
radio.Dispose();
```

## See Also

- [PacketBuilder](PacketBuilder) - Low-level packet construction
- [PacketParser](PacketParser) - Low-level packet parsing
- [Events](Events) - Detailed event documentation

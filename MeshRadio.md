High-level async API for communicating with a MeshCore companion radio.

Handles COBS framing, command/response correlation, and event dispatching.

```csharp
public sealed class MeshRadio : IDisposable
```

## Constructor

```csharp
public MeshRadio(string portName, int baudRate = 115200)
```

| Parameter | Type | Description |
|-----------|------|-------------|
| portName | `string` | Serial port name (e.g., "COM3") |
| baudRate | `int` | Baud rate (default: 115200) |

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `Self` | `SelfInfo?` | Device self-information (populated after connect) |
| `Device` | `DeviceInfo?` | Firmware/model info (populated after DeviceQueryAsync) |
| `IsConnected` | `bool` | Whether currently connected to the device |
| `VerboseLogging` | `bool` | Enable detailed logging to console |
| `PendingMessageCount` | `int` | Number of queued direct messages |
| `PendingChannelMessageCount` | `int` | Number of queued channel messages |

## Static Methods

### ConnectFirstAsync

Scans all ports and connects to the first MeshCore device found.

```csharp
public static async Task<MeshRadio?> ConnectFirstAsync(
    string? preferredPort = null,
    int timeout = 2000,
    int baudRate = 115200,
    bool verbose = false,
    CancellationToken ct = default)
```

**Returns:** `MeshRadio` instance or `null` if no device found.

### FindFirstDeviceAsync

Scans ports and returns info about the first device found without connecting.

```csharp
public static async Task<ScanResult?> FindFirstDeviceAsync(
    int timeout = 2000,
    int baudRate = 115200,
    bool verbose = false,
    CancellationToken ct = default)
```

### ScanAllPortsAsync

Scans all serial ports for MeshCore devices.

```csharp
public static async Task<List<ScanResult>> ScanAllPortsAsync(
    int timeout = 2000,
    int baudRate = 115200,
    bool verbose = false,
    CancellationToken ct = default)
```

### ScanPortAsync

Scans a specific port for a MeshCore device.

```csharp
public static async Task<ScanResult?> ScanPortAsync(
    string portName,
    int timeout = 2000,
    int baudRate = 115200,
    bool verbose = false,
    CancellationToken ct = default)
```

### GetAvailablePorts

Returns all available serial port names.

```csharp
public static string[] GetAvailablePorts()
```

## Instance Methods

### ConnectAsync

Opens connection and retrieves device info.

```csharp
public async Task ConnectAsync(string? preferredPort = null, CancellationToken ct = default)
```

### Disconnect

Closes the serial connection.

```csharp
public void Disconnect()
```

### SendMessageAsync

Sends a text message to a contact.

```csharp
public async Task<bool> SendMessageAsync(
    byte[] pubKeyPrefix,
    string text,
    TextType type = TextType.Plain,
    CancellationToken ct = default)
```

### SendMessageRawAsync

Sends raw bytes as a message.

```csharp
public async Task<bool> SendMessageRawAsync(
    byte[] pubKeyPrefix,
    byte[] data,
    TextType type = TextType.Plain,
    CancellationToken ct = default)
```

### SendChannelMessageAsync

Sends a message to a channel.

```csharp
public async Task<bool> SendChannelMessageAsync(
    byte channelIdx,
    string text,
    CancellationToken ct = default)
```

### SendAdvertAsync

Broadcasts an advertisement packet.

```csharp
public async Task<bool> SendAdvertAsync(CancellationToken ct = default)
```

### GetContactsAsync

Retrieves all contacts from the device.

```csharp
public async Task<List<Contact>> GetContactsAsync(
    uint filterFlags = 0,
    CancellationToken ct = default)
```

### AddContactAsync

Adds a new contact.

```csharp
public async Task<bool> AddContactAsync(
    byte[] pubKeyPrefix,
    string name,
    ContactType type = ContactType.Known,
    CancellationToken ct = default)
```

### RemoveContactAsync

Removes a contact.

```csharp
public async Task<bool> RemoveContactAsync(
    byte[] pubKeyPrefix,
    CancellationToken ct = default)
```

### GetChannelAsync

Gets channel configuration.

```csharp
public async Task<Channel?> GetChannelAsync(
    byte channelIdx,
    CancellationToken ct = default)
```

### SetChannelAsync

Configures a channel.

```csharp
public async Task<bool> SetChannelAsync(
    byte channelIdx,
    string name,
    byte[]? psk = null,
    CancellationToken ct = default)
```

### GetBatteryAsync

Gets battery status.

```csharp
public async Task<BatteryInfo?> GetBatteryAsync(CancellationToken ct = default)
```

### DeviceQueryAsync

Queries firmware/model information.

```csharp
public async Task<DeviceInfo?> DeviceQueryAsync(CancellationToken ct = default)
```

### SetNameAsync

Sets the device's advertised name.

```csharp
public async Task<bool> SetNameAsync(string name, CancellationToken ct = default)
```

### SetCoordsAsync

Sets GPS coordinates.

```csharp
public async Task<bool> SetCoordsAsync(
    double lat,
    double lon,
    CancellationToken ct = default)
```

### SetTxPowerAsync

Sets transmission power.

```csharp
public async Task<bool> SetTxPowerAsync(sbyte dbm, CancellationToken ct = default)
```

### SetTimeAsync

Syncs device time to system time.

```csharp
public async Task<bool> SetTimeAsync(CancellationToken ct = default)
```

### GetTimeAsync

Gets device time.

```csharp
public async Task<DateTime?> GetTimeAsync(CancellationToken ct = default)
```

### RebootAsync

Reboots the device.

```csharp
public async Task<bool> RebootAsync(CancellationToken ct = default)
```

### FactoryResetAsync

Factory resets the device.

```csharp
public async Task<bool> FactoryResetAsync(CancellationToken ct = default)
```

### GetNextMessageAsync

Waits for and returns the next direct message.

```csharp
public async Task<DirectMessage?> GetNextMessageAsync(CancellationToken ct = default)
```

### TryDequeueMessage

Tries to dequeue a direct message without waiting.

```csharp
public bool TryDequeueMessage(out DirectMessage? msg)
```

### TryDequeueChannelMessage

Tries to dequeue a channel message without waiting.

```csharp
public bool TryDequeueChannelMessage(out ChannelMessage? msg)
```

## Events

| Event | Delegate | Description |
|-------|----------|-------------|
| `Connected` | `Action<SelfInfo>` | Fired when connected to device |
| `Disconnected` | `Action` | Fired when disconnected |
| `DirectMessageReceived` | `Action<DirectMessage>` | Fired when a DM arrives |
| `ChannelMessageReceived` | `Action<ChannelMessage>` | Fired when a channel message arrives |
| `AdvertReceived` | `Action<Advert>` | Fired when an advertisement is received |
| `MessageWaiting` | `Action<int>` | Fired when message count changes |
| `ErrorOccurred` | `Action<Exception>` | Fired on errors |
| `PacketSent` | `Action<byte[]>` | Fired when a packet is sent (debug) |
| `PacketReceived` | `Action<byte[]>` | Fired when a packet is received (debug) |
| `RawDataReceived` | `Action<byte[]>` | Fired on raw serial data (debug) |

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

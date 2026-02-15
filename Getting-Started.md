# Getting Started

This guide will help you get up and running with MeshCS quickly.

## Prerequisites

- .NET 8.0 SDK or later
- A MeshCore companion radio (T-Beam, T-Echo, Heltec, etc.)
- USB cable to connect the radio to your computer

## Installation

### NuGet Package

```bash
dotnet add package MeshCS
```

### From Source

```bash
git clone https://github.com/Litruv/MeshCS.git
cd MeshCS
dotnet build
```

## Finding Your Device

### Auto-Discovery

The easiest way to connect is using auto-discovery:

```csharp
using MeshCS;

// Scan all ports and connect to the first device found
var radio = await MeshRadio.ConnectFirstAsync(verbose: true);

if (radio == null)
{
    Console.WriteLine("No MeshCore device found!");
    return;
}

Console.WriteLine($"Connected to: {radio.Self?.Name}");
```

### Manual Connection

If you know the port name:

```csharp
var radio = new MeshRadio("COM11", 115200);
await radio.ConnectAsync();
```

### Scanning Ports

To see all available ports and devices:

```csharp
// Get available port names
var ports = MeshRadio.GetAvailablePorts();
Console.WriteLine($"Available ports: {string.Join(", ", ports)}");

// Scan all ports for MeshCore devices
var results = await MeshRadio.ScanAllPortsAsync(verbose: true);

foreach (var result in results.Where(r => r.Found))
{
    Console.WriteLine($"Found {result.Self?.Name} on {result.PortName}");
}
```

## Your First Program

Here's a complete example that connects, displays device info, and listens for messages:

```csharp
using MeshCS;

// Connect to the first available device
var radio = await MeshRadio.ConnectFirstAsync(verbose: true);
if (radio == null)
{
    Console.WriteLine("No device found. Make sure your radio is connected.");
    return;
}

// Display device info
Console.WriteLine($"Device: {radio.Self?.Name}");
Console.WriteLine($"Public Key: {radio.Self?.PublicKeyPrefix}...");

// Get firmware info
var device = await radio.DeviceQueryAsync();
Console.WriteLine($"Firmware: {device?.FirmwareVersion}");
Console.WriteLine($"Model: {device?.Model}");

// Subscribe to incoming messages
radio.DirectMessageReceived += (msg) =>
{
    Console.WriteLine($"\n[DM from {msg.SenderPrefixHex}]: {msg.Text}");
};

radio.ChannelMessageReceived += (msg) =>
{
    Console.WriteLine($"\n[CH{msg.ChannelIndex}]: {msg.Text}");
};

radio.AdvertReceived += (advert) =>
{
    Console.WriteLine($"\n[Advert] {advert.Name} ({advert.PublicKeyHex[..12]}...)");
};

// Keep running
Console.WriteLine("\nListening for messages. Press Ctrl+C to exit.");
await Task.Delay(Timeout.Infinite);
```

## Sending Messages

### Direct Messages

Send a message to a contact by their public key prefix:

```csharp
// Get all contacts
var contacts = await radio.GetContactsAsync();

if (contacts.Count > 0)
{
    // Send to the first contact
    var contact = contacts[0];
    var success = await radio.SendMessageAsync(
        contact.PublicKey[..6],  // First 6 bytes
        "Hello from MeshCS!"
    );
    
    Console.WriteLine(success ? "Sent!" : "Failed to send");
}
```

### Channel Messages

Broadcast to a channel:

```csharp
// Send to channel 0 (default public channel)
await radio.SendChannelMessageAsync(0, "Hello channel!");
```

## Error Handling

```csharp
radio.ErrorOccurred += (error) =>
{
    Console.WriteLine($"Error: {error}");
};

try
{
    await radio.ConnectAsync();
}
catch (Exception ex)
{
    Console.WriteLine($"Connection failed: {ex.Message}");
}
```

## Cleanup

Always dispose of the radio when done:

```csharp
// Using statement for automatic cleanup
using var radio = await MeshRadio.ConnectFirstAsync();

// Or explicit disposal
radio.Dispose();
```

## Next Steps

- [API Reference](API-Reference) - Complete method documentation
- [Events](Events) - All available events
- [Examples](Examples) - More code samples

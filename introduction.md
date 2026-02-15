# Introduction

MeshCS is a .NET library for communicating with MeshCore companion radios over serial ports. It provides a clean, event-driven API that makes it easy to build applications that interact with mesh radio networks.

## What is MeshCore?

MeshCore is a firmware for LoRa radios that enables mesh networking capabilities. Companion radios running MeshCore firmware can be controlled via USB serial connection, allowing computers and embedded devices to join the mesh network.

## Why MeshCS?

MeshCS provides:

- **Strong typing** - All commands and responses are strongly typed C# classes
- **Async/await** - Modern async patterns for non-blocking communication
- **Events** - Subscribe to radio events like incoming messages and contact updates
- **Low overhead** - Minimal dependencies, just `System.IO.Ports`

## Requirements

- .NET 8.0 or later
- A MeshCore companion radio connected via USB
- The serial port name (e.g., `COM3` on Windows, `/dev/ttyUSB0` on Linux)

## Next Steps

- [Getting Started](Getting-Started.md) - Install and connect to your first radio
- [API Reference](API-Reference.md) - Full API documentation
- [Examples](Examples.md) - Code samples for common tasks
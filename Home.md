# wizctl

A Dart package for controlling Philips WiZ smart lights over UDP.

## Quick Start

```dart
import 'package:wizctl/wizctl.dart';

void main() async {
  // Discover lights on your network
  final lights = await WizDiscovery.discover();
  
  // Control a light
  final light = WizLight('192.168.1.100');
  await light.turnOn();
  await light.setColor(255, 100, 50);
  await light.setScene(WizScene.cozy);
  
  // Combined settings
  await light.send(ControlSignal(state: true, dimming: 80, r: 255, g: 100, b: 50));
}
```

## Wiki Contents

- [Discovery](Discovery.md) - Finding WiZ lights on your network
- [Light Control](Light-Control.md) - Controlling individual lights
- [Group Control](Group-Control.md) - Controlling multiple lights in parallel
- [Scenes](Scenes.md) - Built-in lighting scenes
- [Bulb Types](Bulb-Types.md) - Bulb capabilities and detection
- [Retry Configuration](Retry-Configuration.md) - Retry strategies and configuration
- [Logging](Logging.md) - Debug logging
- [Error Handling](Error-Handling.md) - Exception types and handling
- [Protocol](Protocol.md) - UDP protocol internals
- [CLI](CLI.md) - Command-line interface usage

## Constants

### Network

| Constant | Value | Description |
|----------|-------|-------------|
| `wizPort` | 38899 | UDP port for WiZ communication |
| `defaultTimeout` | 3 seconds | **Per-attempt** timeout for protocol requests |
| `defaultDiscoveryTimeout` | 10 seconds | **Total** timeout window for discovery |

**Important:** 
- `defaultTimeout` is per-attempt - each retry gets its own full timeout
- `defaultDiscoveryTimeout` is total - all broadcasts happen within this window

### Validation Limits

| Constant | Value |
|----------|-------|
| `minBrightness` | 10 |
| `maxBrightness` | 100 |
| `minColorValue` | 0 |
| `maxColorValue` | 255 |
| `minTemperature` | 1000 |
| `maxTemperature` | 10000 |
| `minSpeed` | 10 |
| `maxSpeed` | 200 |

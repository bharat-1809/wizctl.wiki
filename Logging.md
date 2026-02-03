# Logging

Enable logging to see UDP packets for debugging.

```dart
WizLogger.enable(WizLogLevel.debug);
WizLogger.enable(WizLogLevel.verbose);
WizLogger.disable();

// Custom handler
WizLogger.enable(WizLogLevel.debug, callback: (level, message) {
  myLogger.log(message);
});
```

## Levels

| Level | Shows |
|-------|-------|
| `none` | Nothing (default) |
| `error` | Errors only |
| `warn` | Warnings and above |
| `info` | Request/response summaries |
| `debug` | Full packet contents |
| `verbose` | Everything including socket details |

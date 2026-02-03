# Scenes

36 built-in scenes. Dynamic scenes (marked ✓) support a `speed` parameter.

```dart
await light.setScene(WizScene.cozy);
await light.setScene(WizScene.ocean, speed: 150);

// Lookup
WizScene.fromName('cozy');
WizScene.fromId(6);
```

| Name | ID | Dyn | | Name | ID | Dyn |
|------|-----|:---:|---|------|-----|:---:|
| ocean | 1 | ✓ | | spring | 20 | ✓ |
| romance | 2 | ✓ | | summer | 21 | ✓ |
| sunset | 3 | ✓ | | fall | 22 | ✓ |
| party | 4 | ✓ | | deepDive | 23 | ✓ |
| fireplace | 5 | ✓ | | jungle | 24 | ✓ |
| cozy | 6 | | | mojito | 25 | ✓ |
| forest | 7 | ✓ | | club | 26 | ✓ |
| pastelColors | 8 | ✓ | | christmas | 27 | ✓ |
| wakeUp | 9 | ✓ | | halloween | 28 | ✓ |
| bedtime | 10 | ✓ | | candlelight | 29 | ✓ |
| warmWhite | 11 | | | goldenWhite | 30 | |
| daylight | 12 | | | pulse | 31 | ✓ |
| coolWhite | 13 | | | steampunk | 32 | |
| nightLight | 14 | | | diwali | 33 | ✓ |
| focus | 15 | | | white | 34 | |
| relax | 16 | | | alarm | 35 | ✓ |
| trueColors | 17 | | | rhythm | 1000 | ✓ |
| tvTime | 18 | | | | | |
| plantGrowth | 19 | | | | | |

# CLI

```bash
dart pub global activate wizctl
```

```bash
wizctl discover --save
wizctl list

wizctl on -t "Living Room"
wizctl off -t "Living Room"
wizctl brightness -t lamp -b 75
wizctl color -t lamp -c 255,100,50
wizctl temp -t lamp -k 3000
wizctl scene -t lamp -s cozy

wizctl alias --ip 192.168.1.100 -n "Living Room"
wizctl group add -n all -l "lamp1,lamp2"
wizctl group remove -n all

wizctl config path
wizctl config clear --force
```

| Flag | Short | |
|------|-------|--|
| `--target` | `-t` | light/alias/group |
| `--brightness` | `-b` | 10–100 |
| `--rgb` | `-c` | R,G,B |
| `--kelvin` | `-k` | 1000–10000 |
| `--scene` | `-s` | scene name |
| `--name` | `-n` | alias/group name |
| `--lights` | `-l` | comma-separated |
| `--force` | `-f` | skip confirm |

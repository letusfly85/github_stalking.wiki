## Before you do..

Default ulimit is less than 655356, you should increase limit below way.

## Operation

```bash
sudo launchctl limit maxfiles 1000000 1000000
ulimit -n 65536

riak start
```
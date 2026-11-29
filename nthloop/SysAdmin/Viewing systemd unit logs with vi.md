---
title: Viewing systemd unit logs with vi
created: 2026-06-29
modified: 2026-06-29
tags:
  - systemd
---
Using the built-in pager in `journalctl` is sufficient as long as the relevant information can be easily spotted at the end or beginning of the log file. For instance to check the end of the log journal of a given service unit, we can simply do:

```shell
journalctl -e -u example.service
```

It is even possible to _follow_ the logs in real time:
 
```shell
journalctl -ef -u example.service
```

However, if you seek an event or error message with an unknown form at an unknown time, it is difficult to find it with `journalctl` options alone or even by _greping_. In such cases, it is easier to use an external editor to read and navigate the log journal:

```shell
journalctl --no-pager -u example.service | vi -
```
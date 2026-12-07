---
date: '2026-10-29T10:31:30+01:00'
draft: false
title: 'Linux'
weight: 20
---

Ectopass can scale to the analysis of [the Linux kernel](https://github.com/torvalds/linux), one of the biggest software project and find relevant Spectre-V1 weaknesses.

Ectopass was tested on the default configuration of the linux kernel (`defconfig`) for a total of 2650 files.
The [shim compiler](/docs/using/#integration-in-larger-projects) was used to generate the LLVM IR files which Ectopass executes on.

It took in total around 1236 seconds to execute Ectopass on all files which is around half a second per file. 
Only 1425 files contained reported gadgets by Ectopass with up to 213 in a single file.

Because by default Ectopass considers all function parameters to be attacker-controlled, some configuration is
needed to remove a good number of false positives. LLM tools can help building a default configuration file.

The file `socket.c` was looked in a bit more detail since:
* it contains a system call taking as parameters untrusted user values
* it already uses the `array_index_nospec` function from `linux/nospec.h` to mitigate against side-channel attacks

Ectopass reported an interesting result for the function [`__sock_create`](https://github.com/torvalds/linux/blob/aebb7274476403040d582c61478df8f4a7bf9cd3/net/socket.c#L1608).

This function has the following Ectopass configuration:

```toml
[security_tags.__sock_create]
untrusted = ["family", "type", "protocol"]
```

Since `family`, `type` and `protocol` are value coming from userland.

In particular, Ectopass reports a gadget on [line 1673](https://github.com/torvalds/linux/blob/aebb7274476403040d582c61478df8f4a7bf9cd3/net/socket.c#L1673) with `pf->owner`.
This dereference can leak the value of `pf` in a cache timing side-channel and `pf` comes from:

```c
pf = rcu_dereference(net_families[family]);
```

on line 1664. Since `family` is attacker-controlled (and not checked with `array_index_nospec`), `pf` could be any value in memory if executing under speculation. We assume here that its bounds-check on line 1618 starts speculation (which could not be exploitable on all processors).

### Try it yourself!

You can try the Ectopass [demo](https://www.ectopass.com) on this snippet of code that tries to reproduce the issue:

```c
struct net_proto_family {
  int owner;
};

struct net_proto_family *net_families[100];

int __socket(int family) {
  if (family < 0 || family >= 99) {
    return -1;
  }
  struct net_proto_family *pf = net_families[family];
  return pf->owner;
}
```

### What is splat?

**splat** is a binary splitting tool, written in Python.

It is the spiritual success to n64split, originally written to handle N64 ROMs, it also has limited support for PSX binaries.

Code disassembly is handled via [spimdisasm](https://github.com/Decompollaborate/spimdisasm/).

There are a number of asset types built-in (e.g. various image formats, N64 Vtx data, etc) and it is straightforward to add your own data parser if required.


### How does it work?

**splat** takes a [yaml](https://en.wikipedia.org/wiki/YAML) configuration file which tell it *where* and *how* to split a given file.


### Sounds great, how do I get started?

Have a look at the [Quickstart](https://github.com/ethteck/splat/wiki/Quickstart), or check out the [Examples](https://github.com/ethteck/splat/wiki/Examples) page to see projects that are using **splat**.

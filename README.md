<!--
 Copyright (c) 2026 innodisk Crop.
 
 This software is released under the MIT License.
 https://opensource.org/licenses/MIT
-->

# Overview
A simple script based on [mdio-tool](https://github.com/wkz/mdio-tools) for LAN PHY compliance test under linux OS.

# Usage
```bash
./lan-test-mode <port> <addr> <speed> <mode> <tone>
```
For example:
```bash
./lan-test-mode stmmac-0 3 2.5g 4 1
```
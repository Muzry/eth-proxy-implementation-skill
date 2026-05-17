---
name: eth-proxy-implementation
description: Use when resolving the real implementation contract behind a proxy, finding what contract a proxy delegates to, checking EIP-1967 or EIP-1822 storage slots, or identifying proxy pattern type for a given contract address
---

# ETH Proxy Implementation Resolver

## Overview

Resolve the current implementation contract of a proxy by reading standard storage slots or calling getter functions via RPC.

**Always present results as a markdown table** with columns: `Standard`, `Address`, `Type`.

---

## Proxy Standards Quick Reference

| Standard | Slot / Method | Notes |
|----------|--------------|-------|
| **EIP-1967 TransparentProxy / UUPS** | slot `0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc` | OpenZeppelin mainstream |
| EIP-1967 Admin slot | slot `0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103` | Returns ProxyAdmin address |
| **EIP-1822 (legacy UUPS)** | slot `0xc5f16f0fcc639fa48a6947836d9850f504798523bf8c9a3a87d5876cf622bcf7` | keccak256("PROXIABLE") |
| **Zeppelin legacy** | slot `0x7050c9e0f4ca769c69bd3a8ef740bc37934f8e2c036e5a723fd8ee048ed3f8c3` | keccak256("org.zeppelinos.proxy.implementation") — used by USDC |
| **EIP-897** | `implementation()` function | Direct call |
| **OpenZeppelin v1-v2** | `implementation()` / `getImplementation()` | Confirm ABI first |
| **Gnosis Safe** | `masterCopy()` function | Safe proxy only |
| **Beacon Proxy** | slot `0xa3f0ad74e5423aebfd80d3ef4346578335a9a72aeaee59ff6cb3582b35133d50` | Returns Beacon contract address |
| **Diamond (EIP-2535)** | `facetAddress(bytes4 selector)` | Each selector has its own implementation |

---

## Query Methods

### Option 1: cast (Foundry) — Fastest

```bash
PROXY="0xYOUR_PROXY_ADDRESS"
RPC=$ETH_RPC_URL

# EIP-1967 implementation slot
cast storage $PROXY \
  0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc \
  --rpc-url $RPC

# EIP-1967 admin slot
cast storage $PROXY \
  0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103 \
  --rpc-url $RPC

# Zeppelin legacy slot (e.g. USDC)
cast storage $PROXY \
  0x7050c9e0f4ca769c69bd3a8ef740bc37934f8e2c036e5a723fd8ee048ed3f8c3 \
  --rpc-url $RPC

# Function-based (EIP-897 / OZ v1-v2)
cast call $PROXY "implementation()(address)" --rpc-url $RPC
cast call $PROXY "getImplementation()(address)" --rpc-url $RPC

# Gnosis Safe
cast call $PROXY "masterCopy()(address)" --rpc-url $RPC
```

> Storage slots return 32 bytes — `cast storage` formats the address automatically.

### Option 2: Python + web3.py

```python
from web3 import Web3

w3 = Web3(Web3.HTTPProvider("https://mainnet.infura.io/v3/YOUR_KEY"))

PROXY = Web3.to_checksum_address("0xYOUR_PROXY")

SLOTS = {
    "EIP-1967 implementation": "0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc",
    "EIP-1967 admin":          "0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103",
    "EIP-1822 (PROXIABLE)":    "0xc5f16f0fcc639fa48a6947836d9850f504798523bf8c9a3a87d5876cf622bcf7",
    "Zeppelin legacy":         "0x7050c9e0f4ca769c69bd3a8ef740bc37934f8e2c036e5a723fd8ee048ed3f8c3",
    "Beacon":                  "0xa3f0ad74e5423aebfd80d3ef4346578335a9a72aeaee59ff6cb3582b35133d50",
}

for name, slot in SLOTS.items():
    raw = w3.eth.get_storage_at(PROXY, int(slot, 16))
    addr = Web3.to_checksum_address("0x" + raw.hex()[-40:])
    if addr != "0x0000000000000000000000000000000000000000":
        print(f"{name}: {addr}")
```

### Option 3: eth_getStorageAt RPC

```bash
curl -s https://mainnet.infura.io/v3/$INFURA_KEY \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0","id":1,"method":"eth_getStorageAt",
    "params":[
      "0xYOUR_PROXY",
      "0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc",
      "latest"
    ]
  }' | jq -r '.result' | cut -c27-  # last 40 chars = 20-byte address
```

---

## Decision Flow

```dot
digraph proxy_resolve {
    "Read EIP-1967 impl slot" [shape=box];
    "Non-zero?" [shape=diamond];
    "Return impl address" [shape=box];
    "Read EIP-1822 slot" [shape=box];
    "Non-zero?" [shape=diamond];
    "Read Zeppelin legacy slot" [shape=box];
    "Non-zero?" [shape=diamond];
    "Call implementation()" [shape=box];
    "Call masterCopy()" [shape=box];
    "Got result?" [shape=diamond];
    "Likely Diamond or custom proxy" [shape=box];

    "Read EIP-1967 impl slot" -> "Non-zero?";
    "Non-zero?" -> "Return impl address" [label="yes"];
    "Non-zero?" -> "Read EIP-1822 slot" [label="no"];
    "Read EIP-1822 slot" -> "Non-zero?";
    "Non-zero?" -> "Return impl address" [label="yes"];
    "Non-zero?" -> "Read Zeppelin legacy slot" [label="no"];
    "Read Zeppelin legacy slot" -> "Non-zero?";
    "Non-zero?" -> "Return impl address" [label="yes"];
    "Non-zero?" -> "Call implementation()" [label="no"];
    "Call implementation()" -> "Got result?";
    "Got result?" -> "Return impl address" [label="yes"];
    "Got result?" -> "Call masterCopy()" [label="no"];
    "Call masterCopy()" -> "Return impl address" [label="success"];
    "Call masterCopy()" -> "Likely Diamond or custom proxy" [label="fail"];
}
```

---

## Notes

- After resolving, verify the address is a contract: `cast code <addr> --rpc-url $RPC` should return non-empty bytecode.
- To query the implementation at a historical block: pass the block number (hex) as the last parameter in `eth_getStorageAt`.
- Diamond proxies (EIP-2535) have per-function implementations — call `facetAddresses()` to list all facets.
- For proxies with no standard slot and no getter function, inspect the bytecode for `DELEGATECALL` targets: `cast disassemble $(cast code <addr> --rpc-url $RPC)`.

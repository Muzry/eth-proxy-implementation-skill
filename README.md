# eth-proxy-implementation

Resolve the real implementation contract behind an EVM proxy.

## What it does

Reads standard storage slots or calls getter functions via RPC to find the current implementation address a proxy delegates to.

## How to trigger

Just describe what you need:

- "What's the real contract behind `0x1234...`?"
- "Is this address a proxy? What does it point to?"
- "Find the implementation contract for USDC"

## Supported proxy standards

| Standard | Query method |
|----------|-------------|
| EIP-1967 TransparentProxy / UUPS | Storage slot |
| EIP-1822 legacy UUPS | Storage slot |
| Zeppelin legacy (e.g. USDC) | Storage slot |
| Beacon Proxy | Storage slot |
| EIP-897 / OZ v1-v2 | `implementation()` call |
| Gnosis Safe | `masterCopy()` call |
| Diamond (EIP-2535) | `facetAddresses()` call |

## Output

Markdown table with columns: `Standard` | `Address` | `Type`

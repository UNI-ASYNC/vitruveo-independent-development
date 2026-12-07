# Network baseline — 7 December 2026

**Status: Dated read-only observation.** This is not a continuous monitoring report or a security audit.

| Item | Recorded value |
|---|---|
| Network chain ID | 1490 |
| Public RPC | https://rpc.vitruveo.ai |
| Observed block | 5,873,081 |
| Block timestamp (UTC) | 2026-12-07 13:07:57 |
| Block hash | `0x5fd37ca1bc54a4a8d28e980aaae514e1a82398f32a2def14119d1acae8192e65` |
| Genesis hash | `0xac64a02522c4da1c7641bce90ecd6af7ddf97445367d345ff0988764f288e442` |
| Subsequent reported head | 5,873,084 |

Source: read-only Vitruveo Chain Tools queries for chain information, latest block and block zero. The reported head increased during the review. This establishes observed network activity, not validator independence, service availability across all providers, asset value or future uptime.

## Reproduce independently

Use the [block explorer](https://explorer.vitruveo.ai/) or run these read-only requests against the published RPC (PowerShell):

```powershell
$rpc = 'https://rpc.vitruveo.ai'
function Read-Chain($method, $parameters) {
  $body = @{jsonrpc='2.0'; id=1; method=$method; params=$parameters} | ConvertTo-Json -Depth 5 -Compress
  (Invoke-RestMethod -Uri $rpc -Method Post -ContentType 'application/json' -Body $body).result
}
Read-Chain 'eth_chainId' @()
Read-Chain 'eth_getBlockByNumber' @('0x599db9', $false)
Read-Chain 'eth_getBlockByNumber' @('0x0', $false)
Read-Chain 'eth_blockNumber' @()
```

The chain ID should be hexadecimal `0x5d2`. Compare the historical block hash with the recorded value; the latest height will normally change. No wallet connection, private key or transaction is needed.

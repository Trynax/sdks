---
"@morpho-org/blue-sdk": patch
"@morpho-org/blue-sdk-viem": patch
"@morpho-org/morpho-sdk": patch
"@morpho-org/wdk-protocol-lending-morpho-evm": patch
---

Account for Vault V2 fee-recipient share gates when accruing performance and management fees.

Fetch fee-recipient eligibility through both deployless and multicall reads so share supply and deposit slippage calculations match the onchain vault.

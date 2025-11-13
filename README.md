🕵️ Suspicious Interaction Trap
Detects suspicious multi-hop or rapid outbound interaction patterns.

This trap monitors a watched wallet and tracks its outbound interactions with known relay contracts, routers, or recipient clusters (e.g. DEXes, bridges, or mixers).

If multiple contract interactions and value transfers occur within a short block window, and token balances shift sharply between known routers, the trap triggers a security alert.

🧩 Overview
Parameter    Value
Token    0x7728A33EBEBCfa852cf7f7Fc377BfC87C24a701A
Watched Wallet    0xA17187De490dB5F7160822dA197bcAc39d64baCb
Router 1    0xA8A43eB8676f64C6B9Db53495B1Aa3FD9086bEE6
Router 2    0x89Ae05FcE631422393AC3542e6A4329e5290a56E
Threshold    50,000 * 1e18 (adjustable)
🔍 What It Detects

The SuspiciousInteractionTrap identifies potential multi-hop attack or laundering patterns, including:

Rapid token flow from a watched wallet to one or more router contracts in a short timeframe.

Simultaneous or sequential spikes in token balances at multiple routers.

Cases where balance changes exceed a defined threshold within consecutive samples.

Repetitive or same-block movements of significant funds through known routers.

⚙️ Logic Summary

The trap operates in two steps:

collect()

Reads the ERC20 token balance of the watched wallet (WATCHED)

Reads token balances of two key routers (R1, R2)

Includes timestamp + block number for context

Uses try/catch and extcodesize checks to ensure collect never reverts

shouldRespond()

Compares newest (data[0]) and previous (data[1]) samples.

Detects sharp outbound transfer patterns:

Large balance drop in WATCHED

Concurrent increases in R1 or R2

Change exceeds THRESHOLD

If matched, it returns a structured payload triggering a responder alert.

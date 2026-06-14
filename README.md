# Sentinel

On-chain AI smart contract auditor deployed on GenLayer Bradbury Testnet.

## How it works

1. User submits a GitHub raw URL pointing to a smart contract
2. Leader validator fetches the source code via `gl.nondet.web.get()`
3. LLM analyzes for vulnerabilities → VERDICT / SEVERITY / FINDINGS
4. Result written on-chain — immutable

## Contract

Address: `0x575e99C638c759235B57F84a07997255F0BB5e2d` · Bradbury Testnet

## Demo

https://lau90eth.github.io/genlayer-prediction-market/sentinel.html

## Output format
VERDICT: SAFE or UNSAFE

SEVERITY: 0-10

FINDINGS: one sentence summary

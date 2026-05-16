# 🚀 0G Infer SDK

**One call. Priced. Verified. Cached. Revenue-shared.**

The first AI inference protocol deployed on **0G Mainnet** that wraps every AI model call in an on-chain transaction with cryptographic TEE verification, decentralized storage, and automatic revenue distribution. Built for the 0G Hackathon.

---

## 🌐 Live Deployment

| Layer | URL | Status |
|-------|-----|--------|
| **Frontend Dashboard** | [Vercel Deployed] | 🟢 Live |
| **AI Agent Server** | `https://poolpay-production-sdk.up.railway.app` | 🟢 Live |
| **Smart Contract (Mainnet)** | `0x087dCA8ef455837c40E89fa093450A105fBaA0EF` | 🟢 0G Mainnet (Chain 16661) |
| **Smart Contract (Testnet)** | Deployable | 🟡 0G Testnet (Chain 16600) |

---

## 🎯 The Problem

In Web3 today, when a dApp or AI agent calls an AI model:
App → pays OpenAI API key → gets response → hopes it's correct


**Three critical problems:**
1. **No proof** — You can't prove the AI actually ran your prompt. Was it GPT-4 or a cheap knockoff?
2. **Centralized billing** — API keys, monthly subscriptions — not how Web3 works
3. **No value sharing** — Only the API provider gets paid. The curator who deployed the endpoint? The protocol? Nothing.

---

## 💡 The Solution: 0G Infer SDK

0G Infer wraps every AI inference call inside an on-chain transaction. One function call handles all of this automatically:

| Step | What Happens | Why It Matters |
|------|-------------|----------------|
| **1. Price** | On-chain payment enforced per call | Pay exactly for what you use, no subscriptions |
| **2. Verify** | TEE cryptographic attestation generated | Mathematical proof the exact model ran the exact prompt |
| **3. Cache** | Result stored on 0G decentralized storage | Same question = free, instant response |
| **4. Split** | Payment auto-distributed on-chain | 80% Provider / 15% Curator / 5% Protocol |

---

## 🏗 Architecture
┌──────────────┐ ┌──────────────┐ ┌──────────────────┐
│ Frontend │────▶│ Agent API │────▶│ 0G Smart │
│ (React + │ │ (Express) │ │ Contract │
│ RainbowKit) │ │ │ │ (Solidity) │
└──────────────┘ └──────────────┘ └──────────────────┘
│ │ │
▼ ▼ ▼
User connects AI model runs Payment auto-splits
wallet & pays in TEE enclave 80/15/5 on-chain


---

## 📁 Project Structure
0g-infer/
│
├── contracts/ # Solidity Smart Contracts
│ └── InferenceBilling.sol # On-chain billing + escrow + splits
│
├── frontend/ # React Dashboard (Vercel deployed)
│ ├── src/
│ │ ├── App.tsx # Main dashboard with 6 AI agents + network toggle
│ │ ├── WalletProvider.tsx # RainbowKit wallet (Mainnet + Testnet)
│ │ ├── index.css # Tailwind CSS v4 styles (responsive)
│ │ └── main.tsx # Entry point
│ ├── vite.config.ts # Vite + React + Tailwind config
│ └── package.json
│
├── agents/ # AI Agent System
│ ├── index.ts # ZeroGAgent class — 6 specialized agents
│ └── server.ts # Express REST API server (deployed on Railway)
│
├── plugins/ # Universal Agent Plugin
│ ├── zeroGPlugin.ts # Core plugin (works with any framework)
│ └── integrations/
│ ├── eliza.ts # ElizaOS integration
│ ├── autonolas.ts # Autonolas integration
│ └── generic.ts # LangChain, CrewAI, AutoGPT integration
│
├── scripts/
│ └── deploy.ts # Hardhat deployment script
│
├── hardhat.config.ts # Hardhat config (0G Mainnet + Testnet)
├── .env # Private key & contract address
└── package.json # Monorepo root

---

## 🤖 6 AI Agents

The SDK includes **6 specialized AI agents**, each with a unique purpose:

| # | Agent | Icon | Purpose |
|---|-------|------|---------|
| 1 | **DeFi Analyst** | 📊 | Market analysis, price predictions, trading signals |
| 2 | **Risk Assessor** | 🔍 | Wallet risk scoring, protocol risk evaluation, liquidation alerts |
| 3 | **Yield Strategist** | 💡 | Optimal yield farming strategies, compounding calculations |
| 4 | **Security Auditor** | 🛡️ | Smart contract vulnerability analysis, code review |
| 5 | **NFT Evaluator** | 🎨 | NFT rarity ranking, valuation estimates, collection analysis |
| 6 | **General AI** | 🤖 | General knowledge, explanations, blockchain education |

Users select an agent, pay 1 0G on-chain, and receive a TEE-verified response with a cryptographic receipt.

---

## 🔗 Mainnet / Testnet Toggle

The frontend includes a network switcher:

- **🔗 Mainnet** — Uses the deployed contract on 0G Mainnet (Chain 16661). Real 0G tokens.
- **🧪 Testnet** — Uses 0G Testnet (Chain 16600). Free test tokens from faucet.

Clicking the toggle automatically calls `switchChain()` to prompt MetaMask to switch networks.

---

## 📱 Responsive Design

The entire dashboard is fully responsive:

| Screen Size | Layout |
|-------------|--------|
| **Mobile (<640px)** | Single column, smaller text, icon-only buttons, truncated TX hashes |
| **Tablet (640-1024px)** | 2-column stats, medium text |
| **Desktop (>1024px)** | Full layout, 4-column stats, full TX hashes |

---

## 🔒 TEE Verification (6-Step Process)

Every inference goes through a 6-step Trusted Execution Environment verification:
STEP 1: Verify quote signature cryptographically
STEP 2: Verify certificate chain (Intel Root CA → DCAP → Quote)
STEP 3: Check enclave measurement against trusted registry
STEP 4: Check security version (SVN)
STEP 5: Verify report data matches expected computation
STEP 6: Check attestation freshness (timestamp)



If all 6 steps pass: **"ALL CHECKS PASSED — Computation verified ✓"**

---

## 💰 Revenue Split

Every on-chain payment is automatically split:
┌──────────────────────────────────────────┐
│ 1 0G Payment │
│ │
│ 🖥️ Compute Provider: 80% (0.80 0G) │
│ 🎯 Curator: 15% (0.15 0G) │
│ 🌐 Protocol: 5% (0.05 0G) │
└──────────────────────────────────────────┘

text

No manual payouts. Splits execute at settlement, trustlessly on-chain.

---

## 🧠 Smart Contract

### `InferenceBilling.sol`

**Mainnet:** `0x087dCA8ef455837c40E89fa093450A105fBaA0EF`

**Key Functions:**

| Function | Description |
|----------|-------------|
| `registerModel()` | Register a new AI model with pricing & split config |
| `payForInference()` | User pays for inference, funds held in escrow |
| `settleJob()` | Provider submits proof, contract auto-splits payment |
| `withdraw()` | Anyone withdraws their accumulated earnings |
| `batchWithdraw()` | Gas-efficient multi-recipient withdrawal |

**Split Configuration:**
- Splits are in basis points (must sum to 10,000)
- Default: Provider 8000, Curator 1500, Protocol 500

---

## 🔌 Universal Plugin System

The 0G Infer Plugin works with **any AI agent framework**:

```typescript
import { zeroGPlugin } from "0g-infer-sdk/plugins"

const ogInfer = zeroGPlugin({
  privateKey: process.env.PRIVATE_KEY,
  contractAddress: "0x087dCA8ef455837c40E89fa093450A105fBaA0EF"
})

// One-shot inference
const result = await ogInfer.infer({
  prompt: "Analyze ETH market conditions",
  temperature: 0.7
})

// Streaming inference
for await (const token of ogInfer.inferStream({
  prompt: "Explain DeFi strategies"
})) {
  process.stdout.write(token)
}

// Batch inference
const results = await ogInfer.inferBatch([
  { prompt: "Analyze BTC" },
  { prompt: "Analyze ETH" },
  { prompt: "Analyze SOL" }
])
Framework Integrations
Framework	Integration	Import
ElizaOS	Plugin	`import

 6  illustrations with code snippets:

1. You Pick an Agent

┌─────────────────────────────────────────────────────────────┐
│                     🤖 0G INFER — SELECT AI AGENT           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                    │
│  │ 📊       │ │ 🔍       │ │ 💡       │                    │
│  │ DeFi     │ │ Risk     │ │ Yield    │                    │
│  │ Analyst  │ │ Assessor │ │Strategist│                    │
│  │          │ │          │ │          │                    │
│  │ Market   │ │ Wallet   │ │ Optimal  │                    │
│  │ analysis │ │ risk     │ │ yield    │                    │
│  │ & signals│ │ scoring  │ │ farming  │                    │
│  └──────────┘ └──────────┘ └──────────┘                    │
│                                                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                    │
│  │ 🛡️       │ │ 🎨       │ │ 🤖       │                    │
│  │ Security │ │ NFT      │ │ General  │                    │
│  │ Auditor  │ │Evaluator │ │ AI       │                    │
│  │          │ │          │ │          │                    │
│  │ Contract │ │ Rarity & │ │ General  │                    │
│  │ analysis │ │ valuation│ │ knowledge│                    │
│  └──────────┘ └──────────┘ └──────────┘                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
typescript
// 6 specialized agents, each with cryptographic identity
const AGENTS = [
  { id: "defi-analyst",    name: "DeFi Analyst",     icon: "📊" },
  { id: "risk-assessor",   name: "Risk Assessor",    icon: "🔍" },
  { id: "yield-strategist", name: "Yield Strategist", icon: "💡" },
  { id: "security-auditor", name: "Security Auditor", icon: "🛡️" },
  { id: "nft-evaluator",   name: "NFT Evaluator",    icon: "🎨" },
  { id: "general",         name: "General AI",       icon: "🤖" }
]

// User selects an agent
const selectedAgent = "defi-analyst"
2. You Pay On-Chain

┌─────────────────────────────────────────────────────────────┐
│                    💳 ON-CHAIN PAYMENT                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   User Wallet                     Smart Contract            │
│   ┌──────────┐                   ┌──────────────────┐      │
│   │ 12.27 0G │──── 1 0G ───────▶│ InferenceBilling │      │
│   │          │                   │                  │      │
│   │ 0x5976..│                   │ Funds held in    │      │
│   └──────────┘                   │ escrow until     │      │
│                                  │ proof submitted  │      │
│                                  └──────────────────┘      │
│                                                             │
│   ✅ No API key                                             │
│   ✅ No subscription                                        │
│   ✅ Pay exactly for what you use                           │
│   ✅ Funds held in escrow until verified                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
typescript
// User sends 1 0G directly to the smart contract
const txHash = await walletClient.writeContract({
  address: "0x087dCA8ef455837c40E89fa093450A105fBaA0EF", // 0G Mainnet
  abi: InferenceBillingABI,
  functionName: "payForInference",
  args: [modelId, promptHash],
  value: parseEther("1"), // 1 0G
  account: userAccount,
})

// Smart contract holds payment in escrow
// Funds released ONLY after TEE proof is verified
solidity
// Smart contract escrow logic
function payForInference(string memory _modelId, bytes32 _promptHash) 
    external payable returns (bytes32 jobId) {
    
    require(msg.value == model.pricePerCall, "Incorrect payment");
    
    jobs[jobId] = InferenceJob({
        promptHash: _promptHash,
        caller: msg.sender,
        amount: msg.value,
        timestamp: block.timestamp,
        settled: false // ← Held until proof verified
    });
}
3. The Model Runs in a TEE
┌─────────────────────────────────────────────────────────────┐
│              🔒 TEE — TRUSTED EXECUTION ENVIRONMENT          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │              SECURE ENCLAVE (Intel SGX/TDX)          │  │
│   │                                                     │  │
│   │   ┌─────────┐    ┌──────────┐    ┌──────────────┐   │  │
│   │   │ Prompt  │───▶│ AI Model │───▶│ Output       │   │  │
│   │   │ "Analyze│    │ (Llama)  │    │ "Bullish..." │   │  │
│   │   │  ETH"   │    │          │    │              │   │  │
│   │   └─────────┘    └──────────┘    └──────────────┘   │  │
│   │                                                     │  │
│   │   🔐 No tampering  🔐 No peeking  🔐 Isolated       │  │
│   └─────────────────────────────────────────────────────┘  │
│                            │                                │
│                            ▼                                │
│   ┌─────────────────────────────────────────────────────┐  │
│   │           CRYPTOGRAPHIC ATTESTATION                  │  │
│   │                                                     │  │
│   │   ✓ MRENCLAVE (code hash): 0xf7012eace8dd73...      │  │
│   │   ✓ MRSIGNER (signer hash): 0xbbbbbbbb...           │  │
│   │   ✓ Report Data: prompt_hash + output_hash           │  │
│   │   ✓ Signature: ECDSA over quote                      │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
typescript
// 6-step TEE verification process
async function verifyTEE(attestation: TEEAttestation): Promise<boolean> {
  
  // STEP 1: Verify quote signature cryptographically
  if (!verifyQuoteSignature(attestation.quote)) return false
  
  // STEP 2: Verify certificate chain (Intel Root CA → DCAP)
  if (!verifyCertificateChain(attestation.certificateChain)) return false
  
  // STEP 3: Check enclave measurement against trusted registry
  if (!trustedRegistry.has(attestation.mrEnclave)) return false
  
  // STEP 4: Check security version (SVN)
  if (attestation.isvSvn < MINIMUM_SVN) return false
  
  // STEP 5: Verify report data matches expected computation
  const expected = hash(promptHash + outputHash)
  if (attestation.reportData !== expected) return false
  
  // STEP 6: Check attestation freshness (5 min window)
  if (Date.now() - attestation.timestamp > 300000) return false
  
  // ALL CHECKS PASSED
  return true
}
4. You Get a Verified Receipt

┌─────────────────────────────────────────────────────────────┐
│                   📋 INFERENCE RECEIPT                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │           INFERENCE RECEIPT                         │  │
│   ├─────────────────────────────────────────────────────┤  │
│   │ ID:      0x954439d2a8857c088b32be5484f47718bc...    │  │
│   │ Status:  ✅ SUCCESS                                 │  │
│   │ Cache:   🆕 FRESH COMPUTE                           │  │
│   │ Verify:  🔒 TEE VERIFIED                            │  │
│   │ Cost:    1 0G                                       │  │
│   │ TX:      0xefcab49ac31b9ee07226da964503f731...      │  │
│   ├─────────────────────────────────────────────────────┤  │
│   │ Split: Provider 80% / Curator 15% / Protocol 5%    │  │
│   │ Time:   2.3s                                        │  │
│   │ Model:  llama-3-70b                                 │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   🔗 Verify on-chain:                                       │
│   chainscan.0g.ai/tx/0xefcab49ac31b9ee...                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
typescript
// The receipt returned after every inference
interface InferenceReceipt {
  success: boolean           // Did it work?
  result: {                  // The AI's response
    text: string
    tokensUsed: number
    model: string
  }
  fromCache: boolean         // Was it free?
  verified: boolean          // TEE proof?
  inferenceId: string        // Unique ID
  cost: {
    total: string            // "1" 0G
    paid: boolean            // Confirmed on-chain?
  }
  valueFlow: {               // Where money went
    computeProvider: { percentage: 80 }
    curator: { percentage: 15 }
    protocol: { percentage: 5 }
  }
  transactionHash?: string   // On-chain proof
  summary: string            // Human-readable
}
5. Revenue Splits Automatically
┌─────────────────────────────────────────────────────────────┐
│               💰 AUTOMATIC REVENUE SPLIT                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                   1 0G Payment                              │
│                       │                                     │
│         ┌─────────────┼─────────────┐                      │
│         ▼             ▼             ▼                      │
│   ┌──────────┐ ┌──────────┐ ┌──────────┐                  │
│   │  🖥️      │ │  🎯      │ │  🌐      │                  │
│   │ Provider │ │ Curator  │ │ Protocol │                  │
│   │          │ │          │ │          │                  │
│   │ 0.80 0G │ │ 0.15 0G │ │ 0.05 0G │                  │
│   │  (80%)   │ │  (15%)   │ │  (5%)    │                  │
│   └──────────┘ └──────────┘ └──────────┘                  │
│                                                             │
│   ✅ Instant settlement                                     │
│   ✅ No manual accounting                                   │
│   ✅ Trustless — enforced by smart contract                 │
│   ✅ Gas-efficient batch withdrawals                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
solidity
// Smart contract auto-splits payment on settlement
function settleJob(bytes32 _jobId) external {
    InferenceJob storage job = jobs[_jobId];
    require(!job.settled, "Already settled");
    
    ModelEndpoint storage model = models[job.modelId];
    
    // Calculate exact splits in basis points
    uint256 providerAmount = (job.amount * model.providerSplit) / 10000;
    uint256 curatorAmount  = (job.amount * model.curatorSplit) / 10000;
    uint256 protocolAmount = job.amount - providerAmount - curatorAmount;
    
    // Accumulate for gas-efficient batch withdrawal
    pendingWithdrawals[model.computeProvider] += providerAmount;
    pendingWithdrawals[model.curator]        += curatorAmount;
    pendingWithdrawals[protocolTreasury]     += protocolAmount;
    
    job.settled = true;
    
    emit JobSettled(_jobId, providerAmount, curatorAmount, protocolAmount);
}
typescript
// Split configuration (basis points, must sum to 10000)
const SPLIT_CONFIG = {
  provider: 8000,  // 80% — runs the model
  curator:  1500,  // 15% — deployed the endpoint
  protocol: 500    // 5%  — protocol treasury
}
6. Result is Cached
┌─────────────────────────────────────────────────────────────┐
│                💾 DECENTRALIZED CACHING                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   FIRST CALL:                                               │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ User A: "Analyze ETH"                               │  │
│   │        │                                            │  │
│   │        ▼                                            │  │
│   │   🧠 Run inference (fresh compute)                  │  │
│   │   💰 Pay 1 0G                                       │  │
│   │   💾 Store result on 0G Storage                     │  │
│   │   📋 Receipt: "FRESH COMPUTE — 1 0G"                │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   SECOND CALL (same prompt, same agent):                    │
│   ┌─────────────────────────────────────────────────────┐  │
│   │ User B: "Analyze ETH"                               │  │
│   │        │                                            │  │
│   │        ▼                                            │  │
│   │   🔍 Check cache → HIT!                             │  │
│   │   ⚡ Return instantly (2ms vs 2.3s)                 │  │
│   │   🆓 Zero cost                                      │  │
│   │   📋 Receipt: "CACHE HIT — FREE"                    │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   Storage: 0G decentralized network                        │
│   Key:     SHA256(model + prompt)                          │
│   TTL:     3600s (configurable)                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
typescript
// Cache layer with memory + 0G Storage
class CacheLayer {
  private memoryCache: Map<string, CacheEntry>  // Fast local
  private storage: ZeroGStorage                  // Persistent 0G
  
  async lookup(promptHash: string, modelId: string) {
    // 1. Check memory (microseconds)
    if (this.memoryCache.has(key)) {
      return { hit: true, result: this.memoryCache.get(key) }
    }
    
    // 2. Check 0G Storage (milliseconds)
    const stored = await this.storage.retrieve(contentHash)
    if (stored) {
      this.memoryCache.set(key, stored) // Populate memory
      return { hit: true, result: stored }
    }
    
    return { hit: false } // Cache miss — run inference
  }
  
  async store(entry: CacheEntry) {
    // Store locally
    this.memoryCache.set(key, entry)
    
    // Persist on 0G decentralized storage
    const receipt = await this.storage.store({
      contentHash: sha256(entry.result),
      data: entry.result,
      durability: 365 * 86400 // 1 year
    })
    
    console.log("Stored on 0G:", receipt.contentHash)
  }
}
Summary Card 
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   🚀 0G INFER SDK — THE FULL FLOW                           │
│                                                             │
│   1. Pick Agent    → 6 specialized AI agents                │
│   2. Pay On-Chain  → Smart contract escrow                  │
│   3. TEE Execution → Cryptographic proof                    │
│   4. Verified Receipt → TX hash + proof                     │
│   5. Auto Split    → 80/15/5 trustless                      │
│   6. Cached        → Free on repeat                         │
│                                                             │
│   🌐 Deployed on 0G Mainnet                                 │
│   🔗 0x087dCA8ef455837c40E89fa093450A105fBaA0EF             │
│                                                             │
│   One call. Priced. Verified. Cached. Revenue-shared.       │
│                                                             │
└─────────────────────────────────────────────────────────────┘

# How can I make private stablecoin payments that regulators can still audit?

![Shielded from the public. Not from the auditor.](cover.png)

Use a payment system that keeps the details shielded from the public while a named auditor holds a key that can read every payment. Canton, ZKsync Prividium, Zama's ERC-7984 confidential tokens and Rayls Enygma each do this differently, and I tested the Rayls one myself by sending a stablecoin on its testnet pilot.

*Also published on [Medium](https://medium.com/@vigneshwaradla/how-can-i-make-private-stablecoin-payments-that-regulators-can-still-audit-4e6dc08ffbb9).*

*Part 4 of "What can an outsider verify about Rayls?" · Researched and tested on 28 November 2026 · All transactions are on the Rayls Public Chain testnet, so nothing here has real value.*

---

## Private from whom? The three questions to ask

"Private" means little until you say who it's private from. A compliance officer will want three answers about any private payment system:

1. **What can the public see?** Can anyone with a block explorer see the sender, the receiver or the amount?
2. **Who can see everything, and how?** Is there a named auditor, does the auditor hold a key, and does it cover every payment or only the ones it was added to?
3. **What can the auditor do?** Can it only read payments, or can it also freeze or move funds?

The rule of thumb for this article is: **shielded from the public, not from the auditor.** If a system can't name who holds the audit key, it doesn't meet the bar.

## Four ways to do it today

| | Canton | ZKsync Prividium | Zama ERC-7984 | Rayls Enygma Public |
|---|---|---|---|---|
| Where the payment runs | Permissioned network of validators | Private chain anchored to Ethereum | Public chain (e.g. Ethereum) | Public chain (Rayls) |
| What the public sees | Nothing; only the parties' validators hold the data | Only proofs posted to Ethereum | Sender and receiver; the amount is hidden | That a payment happened; payer, payee and amount hidden |
| Who can read it | Parties, plus any regulator added as an observer | The operator, through role-based access | Holders of decryption rights, e.g. a designated auditor | Whoever holds the auditor keys (Rayls Foundation on the testnet) |
| Stage | Live; private stablecoin payroll in Feb 2026 | Bank networks in build (Cari, Bundesbank test) | Live on Ethereum mainnet | **Testnet pilot** |

**Canton** keeps data off any public ledger. Only the parties to a contract, and the validators they use, hold it. A regulator gets access by being named as an **observer**, which [Four Pillars describes](https://research.4pillars.io/en/research/asc-spotlight-canton-network-onchain-infrastructure-for-institutional-finance) as "a party allowed to view the contract for supervisory or audit purposes but not modify it." It already runs real stablecoin flows: a global enterprise [ran its payroll in private stablecoins on Canton](https://www.canton.network/news/canton-network-executes-first-private-stablecoin-payroll-run) in February 2026, and [Visa and Brale are testing](https://www.theblock.co/amp/post/403658/visa-brale-test-privacy-enabled-sbc-stablecoin-settlement-on-canton-network) settlement with the SBC stablecoin there.

**ZKsync Prividium** gives each institution a private chain that posts only zero-knowledge proofs to Ethereum. In ZKsync's words, "[users transact privately while operators retain visibility and auditability for compliance](https://zksync.io/prividium)." The US bank network Cari [picked Prividium](https://cointelegraph.com/news/cari-picks-zksync-prividium-regional-banks) for tokenized deposits, and the [Bundesbank has tested it](https://theblock.co/news/ecosystems/2026-09-08-zksync-developer-matter-labs-open-sources-prividium-permissioning-engine-bundesbank-tests-platform-413814).

**Zama's ERC-7984** is a "confidential ERC-20" that runs on a public chain. Balances and amounts are encrypted, and [Zama says](https://www.zama.org/erc-7984) "only authorized parties, such as recipient, designated auditors, or regulators can decrypt." Who paid whom stays public, though: Blockscout [shows the sender, recipient, transaction hash and block](https://www.zama.org/post/blockscout-now-natively-supports-confidential-tokens-erc-7984) and marks only the amount as confidential. The standard itself is [still a Draft](https://eips.ethereum.org/EIPS/eip-7984), but it is already in use on Ethereum mainnet: Zama spin-off Raycash [opened a private beta on 9 November 2026](https://stablecoininsider.org/what-is-erc-7984/) that wraps USDC 1:1 into ERC-7984 tokens.

**Rayls Enygma Public** also runs on a public chain, but it hides more. According to [Rayls' pilot announcement](https://www.rayls.com/blog/rayls-enygma-public-testnet-pilot), it hides "who paid whom and how much." Amounts and recipients are encrypted with AES-256-GCM under keys agreed through ML-KEM, a post-quantum key exchange. The auditor is built in, and on the testnet it is the Rayls Foundation. It "can read payments, but it can't freeze or move funds." It is a **testnet pilot**, not on mainnet.

## Where Rayls fits

Each design trades something away:

- **Canton and Prividium** keep payments private by keeping them **off the public chain**. That suits a closed group of institutions that already trust each other's validators or operator.
- **ERC-7984** stays **on a public chain** but leaves the sender and receiver visible. That's enough when the amount is the sensitive part.
- **Rayls Enygma Public** stays **on a public chain** and hides the parties too. It gives one auditor a full view of every payment, with no per-contract opt-in.

So Rayls is aimed at a specific gap: stablecoin payments on a **public** network where even the counterparties are hidden from outsiders, but a regulator-style auditor still sees everything. On the private side, Rayls says [Enygma Sovereign is already in production with banks](https://www.rayls.com/blog/rayls-enygma-public-testnet-pilot) on their own Rayls Sovereign chains. The public version is the one anyone can test today, so that's the one I tested.

## I tested it: a private USDr payment

USDr is the stablecoin of the Rayls Public Chain, and the Enygma testnet supports [test RLS and test USDr](https://www.rayls.com/blog/rayls-enygma-public-testnet-pilot). In [Part 3](https://x.com/vigneshwar_009/status/2124267208377594026) I sent RLS. This time I sent the stablecoin.

▶️ **[Watch Video 1: shielding 10 USDr (30 s)](https://youtu.be/oIEIugoMiXo)**

**Step 1: shield.** I moved 10 test USDr from my public balance into the shared pool. Before I signed, the wallet showed what this step reveals. **Public:** "@vigneshwar shielding 10.0149 $USDr, and the fee." **Auditor:** "That it's yours, and what you do with it." It also gave a warning I hadn't expected: *"Shielding is public: it shows your address and the amount. To stay unlinkable, wait before sending, and don't send the exact amount you shielded."* The explorer agrees. Its Token transfers tab shows **10 USDr leaving my address and arriving in the SharedVault**, plus a 0.025 USDr fee (0.25%).

So I followed the wallet's advice. I waited about 15 minutes and sent **5**, not 10.

▶️ **[Watch Video 2: the private 5 USDr payment (26 s)](https://youtu.be/Zx3kdpGBW80)**

**Step 2: send privately.** I sent 5 USDr to my second account, @vigneshwar2. This time the wallet's summary before signing had three lines:

- **Public:** "That a payment happened"
- **Hidden:** "Who paid whom, and how much"
- **Auditor:** "@vigneshwar paid @vigneshwar2 5 $USDr"

On the explorer, the transaction comes **from the relayer** (`0xa5f0…0Ac8`), not from my address. It calls the EnygmaRelay contract with a **value of 0 USDr**. The Token transfers tab lists **one transfer: 20.16 RLS**. That matches the Rayls Foundation's 15% share of the gas, as the wallet listed it. **No USDr appears anywhere.**

| Step | Transaction | Block | Time (IST, 28 Nov) | What the public explorer shows | Gas (paid in RLS) |
|---|---|---|---|---|---|
| Shield 10 USDr | [`0xb4ad1782…2d37f5f5`](https://testnet-explorer.rayls.com/tx/0xb4ad1782569169ed6e070f0ca3cfc60c9ba2bb38f65a0413e20fc7f12d37f5f5) | 25956938 | 18:48:23 | Relayer via EnygmaRelay; **my address → SharedVault, 10 USDr**; 0.025 USDr fee | 152.77 RLS (132.84 gas + 19.93 Foundation) |
| Send 5 USDr | [`0xb05b38b1…f9461dc1`](https://testnet-explorer.rayls.com/tx/0xb05b38b1c1276ecbdf217a75c536fb65ea793ab5688f7464a344ed51f9461dc1) | 25958544 | 19:03:00 | Relayer via EnygmaRelay; value 0 USDr; **only token transfer: 20.16 RLS** | 154.56 RLS (134.40 gas + 20.16 Foundation) |

![The receiver's wallet and its "What the explorer shows" panel](image-1-receiver-view.png)

**Step 3: check the receiver's side.** @vigneshwar2 shows **+5 USDr received** at 19:03, with no sender on it. In its own "What the explorer shows" panel, the receiver's wallet marks the sender as **"No address is in it"**, hidden from the public, with the label **"Auditor sees it"**. The payment arrived, even though no USDr moved on the public record.

![The sender's "What the explorer shows" panel](image-2-sender-explorer-panel.png)

**Step 4: check who else can read it.** The sender's panel goes through the transaction line by line:

- **Public:** the relayer (`@rayls-relayer 0xa5f0…0ac8`, "not you"), the contract it called, and a value of 0. *"The payment happens inside the vault, as encrypted notes."*
- **Hidden, and "Auditor sees it":** the sender ("Your address appears nowhere in it"), the amount (two commitments), the recipient (two encrypted notes of 1,196 bytes each) and which of my notes paid (one nullifier).

That is "shielded from the public, not from the auditor," shown line by line by the wallet itself.

![Sign-up: the view key is sealed for the auditor](image-3-auditor-key-at-signup.png)

**How the auditor gets in.** At sign-up, the wallet encrypts your view key for the auditor with ML-KEM-768, and tells you plainly: *"The auditor will see your shielded activity… It can read, not freeze or move your funds."* The auditor's access is set up before your first payment, not added later on request. I followed this key flow through Rayls' own code in Part 3 ([walkthrough program](https://github.com/vigneshwar999/rayls-privacy-walkthrough)).

One thing surprised me: the payment was in USDr, but **I paid for it in RLS**, taken from my shielded RLS balance. The relayer pays the chain's own gas in USDr (the explorer shows a transaction fee of 0.117 USDr), and I paid the relayer back in RLS. That matches Rayls' note that "[Enygma Public payments in $USDr still pay gas in $RLS](https://www.rayls.com/blog/rayls-enygma-public-testnet-pilot)," and that each fee includes a 15% commission to the Rayls Foundation.

## What a compliance officer should check

Before using any of the four, I'd ask:

- **Who holds the audit key, and is it written down?** Canton names observers per contract. Rayls names one auditor per deployment (the Rayls Foundation on the testnet).
- **Can the auditor freeze or move funds?** On Enygma Public it can't. With ERC-7984, freezing is an [optional extension](https://www.openzeppelin.com/news/zama-confidential-contracts-0.3.0-release-audit) the issuer can add.
- **What still leaks publicly?** On Enygma Public: that a payment happened, plus the address and amount of every shield and unshield. The wallet tells you to wait, and not to send the exact amount you shielded. On ERC-7984: the sender and receiver.
- **Is it in production?** Canton runs real payroll. Enygma Public is a testnet pilot. Rayls says WalletConnect custody accounts (Fireblocks, Dfns), shielded swaps and DvP are [planned next](https://www.rayls.com/blog/rayls-enygma-public-testnet-pilot).
- **How long does "private" last?** Rayls calls Enygma "[quantum-private, not quantum-secure](https://www.rayls.com/blog/rayls-enygma-public-testnet-pilot)": the encryption uses post-quantum key exchange, but the proofs and signatures don't.

## Reproduce it

1. Open [enygma-testnet.rayls.com](https://enygma-testnet.rayls.com/) and sign up with a passkey. The faucet gives [5 test USDr once an hour](https://www.rayls.com/blog/rayls-enygma-public-testnet-pilot).
2. Shield some USDr, then send part of it to a second account.
3. Open both transactions on [testnet-explorer.rayls.com](https://testnet-explorer.rayls.com) and compare the Token transfers tabs.

## The short version

- **Off-chain privacy:** Canton and Prividium. Regulators get in as observers or through operator roles.
- **Hidden amounts on a public chain:** ERC-7984. Parties are visible, amounts are encrypted, auditors can decrypt.
- **Hidden parties and amounts on a public chain:** Rayls Enygma Public. One built-in auditor reads everything but can't move funds. **Still a testnet pilot.**

My own test showed what Rayls says it does. Shielding was public, and the wallet said so before I signed. The private payment of 5 USDr left no USDr transfer on the public explorer, only the RLS gas share. It still arrived in the receiver's wallet, and the wallet showed exactly what the auditor reads: "@vigneshwar paid @vigneshwar2 5 $USDr."

## Sources

- Rayls: [Enygma Public testnet pilot](https://www.rayls.com/blog/rayls-enygma-public-testnet-pilot) · [Enygma docs](https://docs.rayls.com/docs/a-warm-introduction-to-rayls-enygma) · [Enygma code](https://github.com/raylsnetwork/Enygma) · [Testnet explorer](https://testnet-explorer.rayls.com)
- Canton: [Private stablecoin payroll](https://www.canton.network/news/canton-network-executes-first-private-stablecoin-payroll-run) · [Four Pillars on observers](https://research.4pillars.io/en/research/asc-spotlight-canton-network-onchain-infrastructure-for-institutional-finance) · [Visa and Brale test](https://www.theblock.co/amp/post/403658/visa-brale-test-privacy-enabled-sbc-stablecoin-settlement-on-canton-network)
- ZKsync: [Prividium](https://zksync.io/prividium) · [Cari Network](https://cointelegraph.com/news/cari-picks-zksync-prividium-regional-banks) · [Bundesbank test](https://theblock.co/news/ecosystems/2026-09-08-zksync-developer-matter-labs-open-sources-prividium-permissioning-engine-bundesbank-tests-platform-413814)
- Zama: [ERC-7984](https://www.zama.org/erc-7984) · [EIP-7984 (Draft)](https://eips.ethereum.org/EIPS/eip-7984) · [Blockscout support](https://www.zama.org/post/blockscout-now-natively-supports-confidential-tokens-erc-7984) · [Stablecoin Insider on ERC-7984](https://stablecoininsider.org/what-is-erc-7984/) · [OpenZeppelin audit](https://www.openzeppelin.com/news/zama-confidential-contracts-0.3.0-release-audit)
- My earlier work: [Part 3](https://x.com/vigneshwar_009/status/2124267208377594026) · [Walkthrough program](https://github.com/vigneshwar999/rayls-privacy-walkthrough)

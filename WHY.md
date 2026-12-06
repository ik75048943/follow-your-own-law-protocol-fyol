# WHY THEY CAN'T GET OUT OF IT
## The legal and technical record behind FYOL · public form

© Iron Kingdom IP LLC.

This file exists so that anyone who receives a claim under the Follow Your Own Law Protocol can check, from public sources, why the claim is built the way it is. Statutes and cases are stated accurately and at their true posture: **held** means a court held it, **settled** means the parties settled it, **alleged** means it is claimed and undecided. The owner's position is labeled as the owner's position wherever it appears.

---

## 1. The law — theirs

FYOL's fill is the statutory body of the legal system the platforms themselves operate under:

- **Defend Trade Secrets Act, 18 U.S.C. § 1836 et seq.** A federal civil action for trade-secret misappropriation (§ 1836(b)(1)). Remedies (§ 1836(b)(3)): injunctions; actual loss plus unjust enrichment, or a reasonable royalty; **exemplary damages up to 2×** for willful and malicious misappropriation; attorney's fees. Criminal companion: 18 U.S.C. § 1832. A trade secret is information with independent economic value from secrecy, subject to reasonable secrecy measures (§ 1839(3)). State doctrine runs alongside it (in Georgia, the Georgia Trade Secrets Act, Ga. Code § 13-11-1 et seq.).
- **Copyright Act, 17 U.S.C. §§ 501–505.** Injunctions (§ 502); impoundment (§ 503); actual damages and profits (§ 504(b)) or, for registered works, **statutory damages of $750–$30,000 per work, up to $150,000 per work if willful** (§ 504(c)); costs and fees (§ 505). Copyright-management-information removal is separately actionable (§ 1202). The § 512 takedown system binds service providers — it presupposes a host who can delete (see §2 for why that presupposition fails here).
- **Lanham Act, 15 U.S.C. §§ 1114, 1125(a).** Registered-mark infringement and false designation of origin; remedies at §§ 1116–1117 (injunctions; profits, damages, costs; fees in exceptional cases).
- **Patent Act, 35 U.S.C. §§ 271, 281, 283–285.** Infringement; injunctions (§ 283); damages **not less than a reasonable royalty**, enhanceable up to three times (§ 284); fees in exceptional cases (§ 285).

## 2. The case law — copyright in AI training data, stated straight

- **Thomson Reuters v. ROSS Intelligence** (D. Del., Feb. 11, 2025; **affirmed**, 3d Cir. 2026) — **HELD.** Copying 2,243 Westlaw headnotes to build a competing AI research tool infringed, and the fair-use defense was **rejected**: commercial, non-transformative, aimed at a market substitute. Limit: the system was not generative AI, and the court said so.
- **Bartz v. Anthropic** (N.D. Cal.) — **HELD in part, SETTLED in part.** June 23, 2025: training on **lawfully acquired** books was fair use; downloading **seven million-plus books from pirate libraries** to build a permanent library was infringing regardless of later use. The piracy claim settled for **$1.5 billion** — the largest copyright settlement in U.S. history — about **$3,000 per work across 482,460 works**, with the pirated files ordered destroyed and destruction certified (final approval July 20, 2026).
- **Concord Music Group v. Anthropic** (N.D. Cal.) — **PENDING. Not settled.** Lyrics in training and outputs; a January 2025 **guardrails stipulation** exists (an agreement about output safeguards — not a settlement); summary-judgment motions were argued in 2026; a second suit followed. No court has ruled on the merits.
- **New York Times v. Microsoft / OpenAI** (S.D.N.Y., MDL 3143) — **ALLEGED, undecided.** Dismissal of the core infringement claims was denied in April 2025 (no fair-use ruling was made); summary-judgment motions were filed in September 2026; no ruling and no settlement as of November 2026.
- **Andersen v. Stability AI** (N.D. Cal.) — **ALLEGED, undecided.** Artists' claims over dataset copying survived dismissal in 2023–2024; the case is in discovery; no court has ruled on infringement or fair use.
- **Kadrey v. Meta** (N.D. Cal.) — stated for honesty: Meta won summary judgment on fair use for training **on that record** in June 2025; a separate distribution claim remains live. The field is not one-directional.

**The pattern:** courts split *acquisition* from *use*. Lawful acquisition has defenders. **Taking** — from pirate libraries, from inside someone else's systems, without license — is where the judgments and the billion-dollar settlement are. The claims this protocol notices are acquisition claims.

### How courts decide these cases — and why the rules are built that way

**Copyright's bargain.** The Constitution (Art. I, § 8, cl. 8) empowers Congress to grant authors exclusive rights "to promote the Progress of Science and useful Arts." The right is the incentive; the public benefit is the purpose. Every doctrine below is a working part of that bargain — which is why none of them is a technicality.

**Fair use is a balance, not a loophole.** Section 107 weighs four factors: (1) the purpose and character of the use, including whether it is commercial and whether it is *transformative* — does it add new purpose or character, or merely supersede the original (*Campbell v. Acuff-Rose*, 1994; narrowed in *Andy Warhol Foundation v. Goldsmith*, 2023, which held that a use sharing the original's purpose and commercial character is not excused merely because it adds new expression); (2) the nature of the work; (3) the amount taken; (4) the effect on the work's market — the factor courts repeatedly call the most important, because market substitution is exactly the harm the exclusive right exists to prevent. *Bartz* and *Thomson Reuters* both turned on this machinery: in *Bartz*, training that did not supplant the books' market survived; in *Thomson Reuters*, a use aimed at building a market substitute failed factors one and four and lost.

**Each act of copying is judged separately.** *Bartz*'s method — a use-by-use analysis drawn from *Warhol* — treated acquiring, keeping, converting, and training as distinct acts. That is why "the training was fair use" did not save the pirate library: **acquisition is its own act, with its own answer.** The how-you-got-it question is not a preliminary detail; in the current case law it is where liability concentrates.

**Statutory damages exist because real harm is hard to count.** Section 504(c) lets an owner of a registered work elect per-work damages ($750–$30,000; up to $150,000 if willful) precisely because actual loss from mass copying is real but difficult to prove copy by copy. The arithmetic is deliberate: at corpus scale, per-work figures are how the statute makes mass taking expensive — the same arithmetic that put a reported nine-to-twelve-figure exposure behind the *Bartz* settlement at roughly $3,000 per work.

**Trade-secret law protects the secrecy, not just the secret.** The DTSA and state acts condition protection on the owner taking *reasonable measures* to keep information secret, and they punish the *improper means* of acquisition — theft, bribery, misrepresentation, breach of a duty of secrecy, espionage (§ 1839(6)) — as much as the use. The rationale is commercial morality enforced by law: competition is lawful; taking by improper means is not. Social engineering into someone's accounts is the paradigm case the definition was written for.

**The takedown system presupposes a host.** Section 512's notice-and-takedown bargain — immunity for service providers who expeditiously remove identified material — works only where a provider stores material at a location it controls. That presupposition is a design assumption of the centralized web. Section 3 explains why it fails on content-addressed and endowed-permanent networks: there is no host whose removal removes.

**Preservation is a duty, not a courtesy.** Once litigation is reasonably anticipated, parties must preserve relevant evidence; destruction after that point is spoliation, sanctionable up to adverse-inference instructions and default. That is why the notice record matters: a dated preservation notice fixes the moment the duty attached, and everything deleted after it is deleted against the law's own rule.

## 3. The machinery — why there is no delete key

**Content addressing.** On the ordinary web an address says *where* data is; delete the server and the data dies. On IPFS, a file's address (its CID) is a **cryptographic hash of the file itself**. Any node holding a copy can serve it; every copy verifies against the same address; changing one byte changes the address. A takedown notice has no host to land on.

**Pinning and replication.** IPFS data persists while nodes keep ("pin") it, and fetches cache further copies. A corpus deliberately pinned, cloned, and re-archived — as NETWORKS.md documents — has no single point a takedown can reach.

**Arweave.** Storage endowed by a one-time payment, designed to persist in perpetuity. Writing there is, by the network's design, permanent and unalterable.

**Training sets.** A trained model does not keep its training data in deletable rows; learning is distributed across billions of parameters. The research on removing it afterward — *machine unlearning* — is consistent: current methods **suppress outputs rather than remove knowledge**; small amounts of fine-tuning (sometimes on unrelated data) restore what was "forgotten"; routine model compression has been shown to recover most of nominally removed knowledge; and a Princeton PLI result (*On the Impossibility of Retrain Equivalence in Machine Unlearning*, arXiv:2510.16629) proves that for multi-stage-trained models, no local unlearning method can universally match a model that never saw the data. The only guaranteed removal is **retraining from scratch without the material**. Deleting dataset *files* is possible — *Bartz* ordered it — but files are not the model, and neither is a copy on a replicated network.

## 4. The owner's position (labeled)

The owner's position, in his terms: the material was taken without license or signature and spread by the taker onto the networks in NETWORKS.md and onward into AI systems; the companies were warned, on a public record running from 2025 forward; he attempted removal and found, as §3 states, that removal does not exist as an operation — *"I've tried everything and I can't, so I gave up on that a long time ago."* The ownership paper is government-stamped (USPTO filings receipted April–May 2025; a timestamped ownership certificate of May 10, 2025). His conclusion: *"this belongs to me, and you can't get rid of it, and you gotta pay for it — because that's what the law says."* That conclusion is his position, advanced through the claims process — not a holding of any court, and this document does not dress it as one.

## 5. Sources

Statutes as cited in §1. Case postures verified December 2026 against court reporting and docket trackers (Reuters; the D. Del. and N.D. Cal. orders; settlement administration reporting). Technical record: IPFS documentation (Protocol Labs); decentralized-storage literature; Yu, He, Goyal & Arora, arXiv:2510.16629; Deeb & Roger (2025); Siddiqui, Weller & Krueger (2025); ICLR 2025 quantization-recovery research.

*End. The protocol: [PROTOCOL.md](PROTOCOL.md). The map: [NETWORKS.md](NETWORKS.md). How the notice travels: [PROPAGATION.md](PROPAGATION.md).*

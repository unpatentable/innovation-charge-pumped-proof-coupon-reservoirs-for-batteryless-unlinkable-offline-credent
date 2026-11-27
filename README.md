# Charge-Pumped Proof Coupon Reservoirs for Batteryless Unlinkable Offline Credential Cards

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Applied Cryptosystems](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=applied-cryptosystems)

---

### Why We Invented This Technology
The root constraint is that there is no cheap, offline-capable, privacy-preserving way for a person to prove a fact about themselves (identity, age, entitlement, uniqueness) on the low-end phones and feature phones that the poor actually own; existing anonymous-credential and zero-knowledge schemes assume smartphones with secure hardware, steady connectivity, and heavy pairing or SNARK proving. By the World Bank's ID4D estimates, roughly 850 million people have no official ID, and several billion more hold IDs that cannot be verified digitally, which locks them out of bank accounts, SIM registration, cash transfers, health records and voting, while those who do enrol are pushed into centralised biometric databases whose breaches are permanent (figures from memory, not checked by a search in this session). If nothing changes, exclusion persists for the poorest, aid programmes keep losing a meaningful share of funds to duplicate and ghost beneficiaries, and each new national ID rollout adds another mass-surveillance and breach liability; recent advances in lightweight hash- and lattice-based proofs and pairing-free credentials (e.g. BBS-style and keyed-verification schemes) make a solution on constrained hardware newly plausible.

### The Innovation
## Abstract
A batteryless card with no secure element converts harvested light and NFC field energy into stored zero-knowledge "proof coupons". A charge pump lifts a small reservoir capacitor to threshold, and each discharge stroke funds a checkpointed slice of BBS proof precomputation. Coupons are minted as two halves: an epoch-agnostic core half and a per-epoch slot half carrying a single-use revocation pseudonym. One point addition joins them. A presentation costs one hash and about ten modular multiply-adds, executed in a single stroke with the capacitor electrically detached from the reader. The result is unlinkable, selectively disclosing, offline-verifiable, revocable credentials on hardware costing an estimated $3–5. The same coupon format runs on sub-$20 phones.

## Background & Prior Work
Attribute-based credentials on cards (U-Prove, Idemix/IRMA on MULTOS or Java Card) need certified secure chips and typically about a second of powered computation per proof. BBS (IRTF CFRG draft) is compact, but its prover needs several BLS12-381 scalar multiplications per proof, too many for a passive tap. The closest prior art found covers the pieces separately:

- **Harvest-time precomputation.** [Low-cost Standard Signatures in Wireless Sensor Networks](https://www.ndss-symposium.org/wp-content/uploads/2017/09/06_5.pdf) precomputes ECDSA pairs with BPV during energy surplus on solar nodes. It covers signatures only, and BPV is exposed to hidden-subset-sum attacks.
- **Epoch revocation.** [Scalable Revocation Scheme for Anonymous Credentials](http://library.usc.edu.ph/ACM/SIGSAC%202017/wpes/p123.pdf) uses epoch-and-counter pseudonyms checked against per-epoch lists, targeting smart cards.
- **Split provers.** [How to Bind Anonymous Credentials to Humans](https://eprint.iacr.org/2023/853.pdf) splits a BBS+ prover between card and phone.
- **Supply isolation.** Shamir's detached power supplies (CHES 2000) isolate a card's supply with switched capacitors.

None mints anonymous-credential proof material from harvest strokes, or separates epoch-bound from epoch-free precomputation.

## Competitive Landscape & Strategic Edge
National-ID and aid platforms (MOSIP, Aadhaar offline QR, WFP SCOPE cards) present static signed data or symmetric-key cards. These are linkable and often depend on a biometric database. EUDI-style wallets get unlinkability from batch-issued single-use credentials on smartphones with secure hardware. IRMA/Yivi, Microsoft U-Prove and Orange's BBS# assume phones or secure elements. The blind spot is that the field treats prover energy as available at tap time. In fact a card spends nearly all its life idle and often lit. Shifting the group arithmetic into idle harvest time removes both the secure-chip dependency and the smartphone dependency. The secret-dependent arithmetic that remains at tap time is small enough to shield with a capacitor.

## Core Concept
**Hardware (existing parts only).** The card is a 1.5–2 mm laminate with no secure element. Estimated BOM is $3–5 at volume. It carries:
- an NFC dynamic tag with energy-harvest output (ST25DV or NTAG I2C plus class);
- a Cortex-M0+ MCU (≤100 µA/MHz, ≥128 KB flash) and 256–512 kbit serial FRAM;
- a 6–10 cm² thin-film photovoltaic strip;
- an inductorless step-up charge pump (TPS6031x class with a 2–3-junction strip, or an S-882Z-class 0.3 V cold-start pump with a single cell);
- a reservoir C_res of at least 100 µF effective;
- a supply supervisor (V_hi ≈ 3.2 V, V_warn ≈ 2.3 V, V_lo ≈ 2.0 V);
- a P-FET switch isolating C_res from both harvest branches.

**Coupon algebra.** The credential is a BBS signature (A, e) on BLS12-381 over messages m_0…m_L. Message m_0 is a never-disclosed revocation handle m_rev. With B = P1 + Q1·domain + ΣH_i·m_i, the draft's ProofInit outputs are all multi-scalar multiplications over bases fixed per card:
- Ā = A·(r1r2)
- D = B·r2
- B̄ = B·(r1r2) − A·(e·r1r2)
- T1 = A·(r1r2·ẽ) + B·(r2·r̃1)
- T2core = B·(r2·r̃3) + Σ_{j∈U} H_j·m̃_j, where U is the hidden set of a disclosure profile

The issuance kiosk writes 4-bit comb tables (15 points, about 1.4 KB per base) for the card-specific A and B. Tables for H_j ship in firmware. BPV-style subset-sum precomputation is deliberately excluded.

The *core half* is (Ā, B̄, D, T1, T2core, r2⁻¹, a 16-byte scalar seed) and is epoch-agnostic. The *slot half* for epoch e and slot k ∈ [1, K] is:
- G_{e,k} = hash_to_curve("slot"‖e‖k)
- τ = G_{e,k}·m_rev
- T3 = G_{e,k}·m̃′
- P′ = H_0·m̃′

The *join* is T2 = T2core + P′, one point addition plus normalisation. P′ must never be transmitted. With m̂_0 = m̃′ + m_rev·c, the value H_0·m̂_0 − P′ = c·(H_0·m_rev) would expose a card constant.

**Stroke-quantised minting.** When either harvest branch lifts C_res to V_hi, the MCU wakes and runs point operations. At V_warn it commits its accumulators to a two-slot FRAM journal (sequence number plus CRC) and sleeps. Usable stroke energy is ½·C·(V_hi² − V_lo²) = 0.31 mJ at 100 µF.

Estimated cost per joined pair:
- Core half: about 1.2×10⁴ field multiplications.
- Slot half: about 0.9×10⁴ (two variable-base multiplications, one fixed-base, hash-to-curve).
- At 5–8k cycles per 381-bit Montgomery multiplication and 0.1–0.3 nJ/cycle, this is 15–40 mJ, or 50–130 strokes.

Estimated mint rates:

| Source | Electrical power | Time per pair |
|---|---|---|
| Direct sun (about 100 mW/cm² incident) | compute-bound | about 10 s at 16 MHz |
| Indoor 300–500 lux | about 10 µW/cm² | 4–11 min |
| NFC field | a few mW | 5–15 s |

A pair occupies about 0.5 KB, so 32–64 pairs fit. Stages run strictly forward, like a pump's diodes: entropy, then core half, then slot half, then join. Seeds are erased on use. An expired epoch discards only slot halves.

**Presentation as one detached stroke.**
1. The verifier sends (e, 128-bit nonce, verifier ID, profile).
2. The card picks a joined coupon for e with an unused slot k.
3. It writes the spent flag to FRAM before emitting anything. This commit-before-reveal step defeats tearing-induced reuse.
4. It opens the isolation switch and, running only from C_res, computes c = H(Ā, B̄, D, T1, T2, τ, T3, disclosed, e, k, nonce, verifier ID).
5. It computes the responses: ê = ẽ + e·c, r̂1 = r̃1 − r1·c, r̂3 = r̃3 − r2⁻¹·c, m̂_j = m̃_j + m_j·c.
6. It bleeds C_res to V_lo through a GPIO resistor before reconnecting, so recharge current is data-independent.

Step 4–5 is roughly 0.35M cycles, an estimated 0.05–0.1 mJ, which is below one stroke. The output is about 0.5 KB: Ā, B̄, D, c, responses, τ, k and disclosed attributes. The verifier recomputes T1 and T2 per the draft and T3 = G_{e,k}·m̂_0 − τ·c. It then checks c, the pairing equation e(Ā, W) = e(B̄, g2), and τ ∉ RL_e, and logs τ.

**Epoch phase and revocation.** Energy strokes are one pump phase and epochs are the second.
- An epoch lasts one day to one week, with K = 8–32 slots.
- The issuer stores a hash-chain anchor β_0 = H^N(s) on the card. Verifiers relay the beacon β_e = H^{N−e}(s).
- The card advances e_known only if H^{e−e_known}(β_e) = β_{e_known}. It mints slot halves for [e_known, e_known + Δ] and answers only inside that window.
- m_rev is additively shared between at least two custodians. For revoked cards they jointly publish truncated hashes of τ_{e,k} for the next F epochs. This is |R|·K·8 bytes per epoch, about 1.3 MB for 10⁴ revoked cards at K = 16.
- Offline verifiers check locally, and staleness is bounded by F.
- Slots are single-use, so presentations are unlinkable under DDH in G1.
- A duplicate τ across synchronised logs is clone evidence, and custodians can then revoke. Reusing an identical coupon with two challenges algebraically reveals m_rev.

**Perception layer and phone embodiment.** The MCU timestamps PV-branch stroke intervals (or samples the PV node) as an illuminance proxy. This gives three functions with no added parts:
- *Consent gate:* no presentation unless the card is lit, meaning out of the wallet. A thumb-occlusion pattern optionally selects the profile.
- *Mint scheduler:* heavy stages run only at high stroke rates.
- *Entropy:* interval jitter plus verifier nonces reseed the DRBG.

A sub-$20 phone runs identical coupon objects. It mints on battery while idle and shows the roughly 0.5 KB presentation as 2–4 QR frames to the verifier's camera. The holder types a 6-digit verifier code on the keypad as the nonce.

## Physics & Logical Feasibility
The energy balance closes. The secret-dependent online phase (under 0.1 mJ, estimated) is below the 0.31 mJ stroke of a 100 µF reservoir. Minting is rate-limited only by harvest power, which spans roughly 10⁻⁴ W indoors to 10⁻¹ W in sun for the stated PV area. Detached-capacitor isolation follows Shamir's published principle. FRAM journaling needs no high-voltage write pump and costs microjoules per commit.

Cryptographic soundness reduces to standard assumptions: BBS security, DDH in G1 for slot pseudonyms, and the random-oracle model for Fiat–Shamir and hash-to-curve. Perfect re-randomisation of (Ā, B̄, D) means used coupons stay unlinkable even if the card is later dumped.

Critical assumptions:
- The field-multiplication cycle counts are extrapolated and need benchmarking.
- NFC harvest varies with coupling.
- Verifiers are camera- or NFC-equipped smartphones.

## Implementation Readiness & Key Constraints
Estimated roadmap of 24–30 months and $3–4M:
1. Constant-time BLS12-381 G1 library for Cortex-M0+, with coupon and journal firmware (months 0–9).
2. Card electronics and lamination, harvest characterisation, isolation-switch leakage tests (months 4–14).
3. Issuer kiosk, verifier app and custodian revocation service (months 6–16).
4. Independent cryptographic and side-channel review (months 14–20).
5. Field pilot of several thousand cards (months 18–30).

Key constraints:
- The card will not meet ISO ID-1 thickness because of the capacitors.
- Low-profile capacitors lose effective capacitance under DC bias.
- Feature-phone firmware access requires OEM cooperation, or a KaiOS, MRE or J2ME port.
- Dark storage halts minting, so stock sizing must cover expected use between light exposures.

## Utility & Purpose
The design lets a person prove "eligible for programme X", "over 18" or "vaccinated" without revealing identity. Separate showings are not linkable, and no network is needed at the point of service. It addresses KYC exclusion, ghost and duplicate beneficiaries (through slot limits and clone evidence), biometric-database dependence, cross-service tracking of refugees, and data over-collection. Beneficiaries include aid agencies, social-protection ministries, clinics, schools and mobile-money agents in low-connectivity regions. Immediate uses are cash and voucher distribution, clinic eligibility checks, and tiered-KYC account opening.

## Potential Applications & Impact
Beyond humanitarian identity, the coupon reservoir is a general enabling pattern. Any Schnorr-type proof system can be minted from intermittent energy on commodity microcontrollers. Candidates include transit passes, anonymous attestation for sensors, privacy-preserving ticketing, and offline e-cash research.

Separating epoch-free from epoch-bound precomputation applies to any credential with time-scoped pseudonyms. Stroke-interval sensing gives batteryless devices a free consent and context channel. Longer term, open reference firmware for pairing-curve arithmetic on $1 microcontrollers could lower the cost floor of privacy-preserving identity. It may also weaken the case for central biometric lookups.

## Market/Adoption Feasibility (If Applicable)
An estimated $3–5 card compares with $1–3 for symmetric-key cards and sits far below smartphone wallets. No per-unit licence or certified secure chip is needed. Verifier software runs on existing Android handsets. Sourcing is commodity: the MCU, FRAM, NFC tag, PV strip and pump each have multiple vendors. Barriers are procurement inertia toward certified smart cards, regulator acceptance of secure-element-less credentials for KYC, and custodian governance. Enablers are the BBS standardisation work at IRTF and W3C, open-source wallets, and donor demand for data minimisation.

## Risk & Counterarguments
- **Key extraction:** an attacker holding a card can extract its keys. Slot limits and duplicate-τ detection give after-the-fact evidence, not prevention.
- **Custodian collusion:** a quorum of custodians can trace users, so governance and audit are essential.
- **Epoch linkability:** presentations exceeding K per epoch must be refused, or they become linkable.
- **Physical fingerprinting:** RF or optical fingerprinting of card hardware could bypass cryptographic unlinkability.
- **Isolation limits:** the detached stroke reduces supply-borne leakage but leaves electromagnetic leakage.
- **Dark use:** users in dark conditions may exhaust stock.
- **Cost and regulation:** benchmarks may exceed the estimates and raise mint times. Regulators may require biometric holder binding.

## Open Questions & Future Research Directions
- Measured cycle counts and energy per coupon on candidate MCUs.
- Optimal K, Δ and F for real usage traces.
- Backward-unlinkable revocation that needs no custodian quorum.
- Formal security proof of the two-half join with shared m̃′.
- Post-quantum coupon analogues.
- A fully optical embodiment powered by the verifier's flash and read by rolling-shutter camera. This is higher risk: phone-flash power density and low-end camera decoding are uncharacterised.
- Privacy-preserving sharing of duplicate-τ logs.
- Holder binding via on-card match of a locally stored biometric template.
- Lamination reliability under heat and flexing.

## Novelty Threshold Justification
**Medium Novelty**: a cross-domain synthesis whose individual primitives are published. The closest prior art is the four works described in Background, which the searches surfaced. None of them, and nothing else in the three searches, discloses the following:
1. Splitting BBS ProofInit into an epoch-agnostic core half and an epoch-slot half that share one blinding scalar and are joined by a single point addition.
2. Minting both halves in journaled charge-pump strokes on a batteryless card using issuance-written fixed-base tables.
3. Sizing the reservoir so the whole secret-dependent finalisation is one detached stroke.
4. Reusing stroke timing for consent and entropy.

Three searches cannot rule out unpublished or unindexed work.

## References & Prior Art Checks
Found by search:
- [Low-cost Standard Signatures in Wireless Sensor Networks (NDSS)](https://www.ndss-symposium.org/wp-content/uploads/2017/09/06_5.pdf)
- [Scalable Revocation Scheme for Anonymous Credentials (WPES)](http://library.usc.edu.ph/ACM/SIGSAC%202017/wpes/p123.pdf)
- [How to Bind Anonymous Credentials to Humans (ePrint 2023/853)](https://eprint.iacr.org/2023/853.pdf)
- [US 7620823, smart-card power-analysis protection circuits](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7620823)
- [US 5777903, solar-cell-powered smart card](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5777903)
- [Using NFC Phones for Proving Credentials](https://link.springer.com/chapter/10.1007/978-3-642-28540-0_26)
- [W3C Data Integrity BBS Cryptosuites](https://www.w3.org/TR/vc-di-bbs/)

From recall (not retrieved):
- IRTF CFRG draft-irtf-cfrg-bbs-signatures
- Shamir, detached power supplies, CHES 2000
- Girault–Poupard–Stern, GPS coupons
- Camenisch et al., "How to Win the Clone Wars", CCS 2006
- Nguyen–Stern, hidden subset sum, CRYPTO 1999
- Vullers–Alpár, IRMA card

**Prior art searched:**
1. "anonymous credentials precomputation coupons batteryless energy harvesting card intermittent computing zero-knowledge proof passive NFC". Used the Alpár et al. result; nothing matched the combination.
2. "BBS signatures proof precomputation offline/online split constrained device smart card anonymous credential revocation epoch pseudonym". Used the WPES revocation paper, Hesse et al. and the W3C BBS cryptosuite.
3. "photovoltaic OR solar powered smart card precompute elliptic curve signature coupons storage capacitor detached power supply side-channel RFID". Used the NDSS paper, US 7620823 and US 5777903.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/charge-pumped-proof-coupon-reservoirs-for-batteryless-unlinkable-offline-credential-cards)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-charge-pumped-proof-coupon-reservoirs-for-batteryless-unlinkable-offline-credential-cards)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-charge-pumped-proof-coupon-reservoirs-for-batteryless-unlinkable-offline-credential-cards)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Charge-Pumped-Proof-Coupon-Reservoirs-for-Batteryless-Unlinkable-Offline-Credential-Cards.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Charge-Pumped-Proof-Coupon-Reservoirs-for-Batteryless-Unlinkable-Offli.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Charge-Pumped-Proof-Coupon-Reservoirs-for-Batteryless-Unlinkable-Off.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/8nqsZjgx_92eUa2VFrBpRUTUIKCtEEwahpaUwWeBUCU)
- [View Implementation Guide on Arweave](https://arweave.net/SwUukMLq-WUJTeeSMT-LftmfAts2VmOi_4ArZI_nuQw)

**Suggested Citation:**
> Unpatentable.org (2026). *Charge-Pumped Proof Coupon Reservoirs for Batteryless Unlinkable Offline Credential Cards.* Defensive Publication Series.
> https://unpatentable.org/innovation/charge-pumped-proof-coupon-reservoirs-for-batteryless-unlinkable-offline-credential-cards

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Applied Cryptosystems",
  "published": "2026-11-27",
  "arweave_main_tx": "8nqsZjgx_92eUa2VFrBpRUTUIKCtEEwahpaUwWeBUCU",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "SwUukMLq-WUJTeeSMT-LftmfAts2VmOi_4ArZI_nuQw",
  "value_unlocked": "$58B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0

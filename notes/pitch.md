# WALRUS SECURITY — Shark Tank Viva Pitch

> AI-powered security testing. *Find vulnerabilities before attackers do.*
> Founders: **Anshuman Atrey** (CEO / security eng) + **Gayatri Jaiswal** (co-founder). 51% women-led.
> Product: `walrus-zero` (formerly AISHA). Stage: product built, pre-launch, incorporating now.

---

## ⚡ The 30-second hook (open with this, memorize it)

> "Every company is one forgotten endpoint away from a breach. Today, to find that hole, you
> hire a penetration tester — you pay one to five lakh, you wait three weeks, and you get a PDF
> that's already stale the day you ship your next release.
>
> We built **Walrus** — an AI security platform that does what a senior penetration tester does:
> maps your entire attack surface, tests it across 50+ vulnerability classes, and then **chains
> the small bugs into the one real attack that actually breaches you** — in minutes, continuously,
> for a fraction of the price.
>
> We find vulnerabilities before attackers do."

---

## THE 5 MANDATED ANSWERS

### 1. The problem
- Every app is under attack, and the attack surface grows with **every single deploy**.
- The way you find real vulnerabilities today is a **manual pentest**: ₹50k–₹5L per engagement,
  2–4 weeks of waiting, **point-in-time** (stale the moment you ship again), and **talent-scarce**
  (not enough skilled pentesters on Earth to cover demand).
- Automated scanners exist (Nessus, Acunetix, Burp) but they **drown you in false positives** and
  a pile of isolated "medium" findings. They never tell you *what actually gets you breached* — so
  security teams stop trusting them and ignore the output.
- **India, right now:** CERT-In directives, the RBI cybersecurity framework, and the DPDP Act 2023
  now *mandate* security audits for fintech and SMBs. Demand is exploding. Supply of auditors is not.

### 2. The solution & value proposition
Walrus is an **autonomous, AI-driven security testing platform**. Four moves:

1. **Reconnaissance** — auto-maps your full attack surface: endpoints, subdomains, open ports,
   exposed services. Builds the map *before* scanning starts.
2. **Multi-vector scan** — a multi-agent engine tests **50+ attack classes** in parallel: SQLi, XSS,
   SSRF, IDOR, command injection, path traversal, auth/session, API/GraphQL, cloud. Full **OWASP Top 10**.
3. **AI validation** — every finding is cross-checked by AI to kill false positives. *This is the
   trust unlock* — it's why our output is something you act on, not ignore.
4. **Attack chaining (THE MOAT)** — Walrus reasons *across* findings like a red-teamer. It takes a
   lone "medium" SSRF, pivots it through cloud metadata → stolen IAM credentials → an S3 data breach,
   and **proves the CVSS 9.8 blast radius**. Not a checklist — a proof.

> **Value prop in one line:** *The judgment of a senior penetration tester — automated, continuous,
> and 10x cheaper. Minutes, not weeks.*

Output: a PDF report with PoC evidence, CVSS scores, remediation guides, mapped to the compliance
standard the customer is being audited against.

### 3. Target customers
- **Beachhead: Indian fintechs + funded SaaS SMBs (50–500 people)** who *must* pass CERT-In / RBI /
  SOC 2 / PCI audits but can't afford — or can't wait weeks for — a boutique consultant.
- **Why this segment wins:**
  - **Regulatory gun-to-the-head** — they *have* to audit; it's not a "nice to have."
  - **Budget already exists** — it's a compliance line item, not a new spend we have to justify.
  - **Fast sales** — self-serve free trial, no 9-month enterprise procurement cycle.
  - **Founder-market fit** — I'm a security engineer at a fintech (Unitpay). I *am* the customer; I
    know exactly who has this pain and who signs the cheque.
- **Expansion path:** dev teams shipping continuously (CI/CD integration) → mid-market globally →
  enterprise (SSO, RBAC, data residency — already on the roadmap).

### 4. Revenue model
**SaaS subscription, tiered + usage-based** *(prices illustrative — tune before pitching):*

| Tier | Price | For |
|------|-------|-----|
| **Starter** (self-serve) | ~₹2,500/mo | 1 target, weekly scans — indie devs / small SMB |
| **Team** | ~₹15,000/mo | 5 targets, CI/CD integration, REST API |
| **Business** | ~₹50,000/mo | unlimited targets, SSO/RBAC, compliance-mapped reports |
| **Enterprise** | custom | data residency, SLA, audit logs, dedicated support |

Plus: **usage overage** (per extra target/scan) and a high-margin **compliance-report add-on**
(CERT-In / SOC 2-mapped deliverable) tied to a *mandatory* event.

**Why it's a great business:**
- **Recurring** — security is continuous, not one-time. Code changes daily → they scan forever.
- **High gross margin** — a scan costs us cents of compute; it replaces a ₹50k–₹5L manual engagement.
  Enormous pricing power.
- **Regulatory-driven retention** — they re-audit every release / every quarter, by law.
- **Land-and-expand** — one target today, the whole org tomorrow.
- **Data flywheel** — every scan teaches our attack-chain engine more real exploit paths.

### 5. Why invest
- **Why now:** CERT-In + RBI + DPDP mandates *and* AI finally good enough to do red-team reasoning.
  The window is open right now — first mover in India-first AI security testing.
- **Moat:** the **attack-chaining correlation engine**. Anyone can wrap a scanner; chaining bugs into
  *proven* exploit paths is the hard, defensible IP — and it's exactly what fixes the false-positive
  problem that made every previous scanner fail.
- **Founder-market fit:** Anshuman — purple-team hacker, fintech security engineer at Unitpay (SF),
  5x hackathon winner, *built the product*. Gayatri — co-founder, 51% women-led structure that
  unlocks women-founder capital and grant tracks.
- **Capital efficiency:** a non-dilutive government grant stack is already mapped (SISFS, NIDHI
  PRAYAS, TIDE 2.0, and more — targeting ₹2–3 Cr in 12 months). **Your equity buys GTM; the
  Government of India funds the R&D.** You're not carrying us alone.
- **The ask (notional for viva):** a small strategic round to land our **first 10 paying design
  partners** over two quarters and complete **CERT-In empanelment**. Grants cover R&D; equity covers
  go-to-market.

---

## 🎯 HONEST-STATE GUARDRAIL — read before you walk in

The website shows **target-state metrics** (500+ teams, 12,000+ scans, 99% accuracy). **These are
vision/marketing, NOT current traction.** If a shark asks "you have 500 customers?" and you bluff,
you lose the room. Own your real stage — it's strong:

> "Product platform is **built and tested** — recon, scanner, findings, reports, dashboard, all live.
> The multi-agent scan engine is in **private testing**, and the AI attack-chaining layer is our
> active build. We're **pre-revenue, incorporating now** — both directors registered, DPIIT
> recognition next — and we've **mapped ₹2–3 Cr of non-dilutive grant funding**. The raise is to land
> our first 10 design partners."

That is a *legitimately impressive* stage for a 21-year-old founder. Confidence comes from owning it,
not inflating it.

---

## 🦈 ANTICIPATED SHARK QUESTIONS — kill-shot answers

**"Burp / Nessus / Acunetix already do this. Why you?"**
> "Those give you a *list*; we give you a *verdict*. They flood you with isolated findings and false
> positives — which is exactly why security teams ignore them. Walrus validates every finding with AI
> and *chains* them into the one real attack path that breaches you. We don't compete on 'more scans' —
> we compete on 'is this actually exploitable,' which is the only question that matters."

**"Isn't your AI just a GPT wrapper?"**
> "The scanning is deterministic security tooling — not AI. The AI does two narrow jobs: false-positive
> validation and cross-finding attack-chain reasoning. The value is in the correlation logic and the
> security context we feed it, not the model. Models are a commodity; the red-team reasoning layer on
> top is the product."

**"How do you get your first customers?"**
> "Compliance is the wedge. Indian fintechs and SaaS companies *must* pass CERT-In/RBI/SOC 2 audits —
> it's not optional. I'm a security engineer at a fintech; I know who has this pain and the budget. We
> land design partners through that network, the free trial removes friction, and the compliance-mapped
> report is the thing they already pay consultants over a lakh for."

**"What stops Google / CrowdStrike / a big player from crushing you?"**
> "Big players sell to big enterprises with big sales teams — they *ignore* the Indian SMB/fintech
> mid-market because the deal sizes are too small for their motion. That's our beachhead. By the time
> we're worth their attention, we own the segment, the compliance integrations, and the data flywheel."

**"Traction? Revenue?"**
> "Pre-revenue, pre-launch. Product platform built and tested, engine in private testing. Incorporating
> now, DPIIT next, ₹2–3 Cr of non-dilutive grants mapped. The raise lands our first 10 paying design
> partners over two quarters." *(Own it — never fake a number.)*

**"Why is this venture-scale, not a consulting shop?"**
> "Consulting trades hours for money and doesn't scale. Walrus is software — once the engine works, the
> marginal cost of a scan is cents, and every customer scans continuously forever because their code
> changes every day. Recurring, high-margin, and the attack-chain dataset compounds into a moat."

**"What's your defensible IP?"**
> "The attack-chaining correlation engine and the validated-findings dataset. Every scan teaches the
> system more real exploit paths. Competitors copy a feature list; they can't copy accumulated
> chain-reasoning and locked-in compliance integrations."

**"What keeps you up at night / what's the risk?"**
> "Two things. One — false negatives: missing a real bug erodes trust faster than anything, so our
> validation bar is conservative by design. Two — liability: we do *authorized, scoped, consented*
> testing only, never a weapon. We treat that as a feature — zero-trust scanning architecture, full
> audit logs, enterprise-grade from day one."

**"Why the name 'Walrus'?"** *(the fun one — use if your own reason isn't better)*
> "A walrus hunts in dark, murky water — it finds prey it can't see, using its whiskers. That's us: we
> sense the vulnerabilities hidden in your attack surface that you can't see. Thick-skinned, hard to
> kill, owns its territory."

---

## 📊 NUMBERS (if a shark wants market size)

*Approximate — verify if you want hard citations:*
- **TAM:** global application-security testing market ~**$10B+**, growing **~20% CAGR** toward $25B+.
- **SAM:** India cybersecurity services — one of the fastest-growing markets globally, driven by
  CERT-In / RBI / DPDP audit mandates.
- **SOM (beachhead, bottoms-up):** ~10,000 Indian fintechs + funded SaaS needing recurring audits.
  Even **5% × ₹1.8L/yr ≈ ₹9 Cr ARR** from the beachhead alone — before global expansion.

---

## 🎬 THE CLOSER

> "Security today is a luxury — slow, expensive, only the big players can afford to do it right.
> Walrus makes senior-pentester-grade security something *every* company can run on *every* release,
> for the price of a SaaS subscription. We find the vulnerabilities before the attackers do — and we'd
> love you on the cap table while we do it."

*(Optional swagger line, if the room is right):* "Recon is our Domain Expansion — the moment we map
your attack surface, every hidden vector is forced into the open. The attack-chain engine is the
cursed technique: we take the cuts nobody fears and chain them into the fatal one."

---

## ▶️ DEMO MOVE (strongest close if allowed)

Have it running live on `localhost:3000` as your visual:
```bash
cd /Users/atrey/Desktop/aisha-alpha/walrus-zero
pnpm dev
```
Walk them: **landing (the attack-chain section is your hero)** → `/scan/new` (add target) →
`/scanner` / `/recon` → `/reports` (the PoC + CVSS output). The attack-chain panel on the landing page
*is* your pitch made visual — point at it when you explain the moat.

---

## 📌 SEPARATE: AWS/DevOps/System Design viva (from Jun 19) — quick checklist
This is a *different* evaluation. For it: deployment live & accessible (Vercel for the frontend),
architecture diagram ready (`public/img-05-arch.png`), **3–5 min walkthrough video recorded**,
screenshots/logs/credentials on hand, and a backup recording in case of cloud downtime.

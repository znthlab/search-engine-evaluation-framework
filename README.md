# SEARCH ENGINE EVALUATION FRAMEWORK

**Last Reviewed:** December 29, 2026

> **Maintainer's Note:**
> Most "private search" recommendations are marketing disguised as objective advice. They perpetuate the false premise that querying a centralized database can be made perfectly anonymous. It cannot. The act of searching inherently generates an intimate behavioral profile (query text, timestamp, originating IP, and click-through behavior). This framework is designed for users who need to understand the actual architectural trade-offs between result efficacy, index independence, and data minimization—without the marketing fluff.

---

## Scope and Exclusions

This framework applies specifically to general-purpose web search engines evaluated through a high-privacy, operational security (OpSec) lens. The following are intentionally omitted:

- **AI Chatbots and LLM Search (e.g., Perplexity, Copilot, Duck.ai):** These are telemetry honeypots by design, requiring persistent session tracking and prompt logging. Explicitly excluded.
- **Pure Local/Desktop Search (e.g., Recoll, Everything):** Excellent for OpSec, but they do not index the live web and fall outside the scope of this evaluation.
- **Dark Web Specific Engines:** Tools designed exclusively for .onion or I2P indexing serve a niche threat model distinct from clearnet navigation.

---

## Selection Methodology

Solutions are evaluated on four primary criteria:

1. **Index Independence vs. Meta-Search Reliance:** The most critical architectural differentiator. Vendors must either operate a truly independent web crawler, or act as a strict, verifiable proxy that aggressively strips all identifying metadata *before* querying upstream providers. Reliance on upstream APIs without robust proxying is a severe supply-chain vulnerability.
2. **Metadata Minimization:** Strict no-logs policies. Vendors must not log IP addresses, search queries, or click-through rates, and must prohibit the sale or sharing of data with third-party brokers.
3. **Client Integrity and Browser Engine Reality:** The search interface must not rely on mandatory JavaScript for core functionality. Vendors must enforce strict Content Security Policies (CSP) and `Referrer-Policy: no-referrer` to prevent browser fingerprinting and query leakage. Furthermore, evaluations must account for the underlying browser engine: while modern Chromium holds a structural advantage in default content sandboxing and strict site isolation, Gecko-based browsers (e.g., Firefox, LibreWolf) remain viable alternatives **if** aggressively hardened via comprehensive `user.js` configurations (e.g., disabling dangerous APIs like WebGPU/asm.js, enforcing strict Enhanced Tracking Protection, and eliminating telemetry). Evaluators should recognize the difference between vanilla Gecko browsers and purposefully hardened configurations.
4. **Jurisdictional Reality:** While less critical than for VPNs (since a true no-logs architecture leaves nothing to seize), jurisdiction still matters for forward-looking compelled logging or gag orders. Preference is given to decentralized architectures or jurisdictions with strong privacy precedents.

---

## Tiered Provider Assessment

### TIER 1: OPTIMAL BASELINE (Recommended)

**1. Mojeek**
- **Architecture:** Independent web crawler and index (MojeekBot). Based in the UK.
- **Pros:** Does not rely on Google or Bing APIs. It is the only viable, truly independent search index in the Western world with a strict, verified no-tracking policy that has remained in place since 2006. 
- **Cons:** UK jurisdiction (Five Eyes). The search index is smaller than mainstream alternatives, meaning obscure queries may yield fewer results.
- **Verdict:** The best ready-to-use, independent index available. The UK jurisdiction is a theoretical risk, but their strict no-logs architecture means there is no historical data to hand over, neutralizing the practical risk.

**2. Vetted Public SearXNG Instances**
- **Architecture:** Open-source, federated meta-search engine. Actively maintained with a rolling release model.
- **Pros:** Decentralized. A properly configured public instance strips the user's IP, User-Agent, and Referer headers before querying upstream providers, breaking the link between the user and the upstream search engine.
- **Cons:** Requires trusting the specific instance operator. Furthermore, mainstream engines actively throttle or serve CAPTCHAs to known public SearXNG IP ranges, which can degrade reliability over time.
- **Verdict:** The optimal choice for users who cannot self-host but require the metadata-stripping benefits of the SearXNG architecture.

**3. Kagi Search**
- **Reality:** Operates on a strict paid-subscription model, which successfully eliminates the financial incentive for ad-driven tracking, telemetry monetization, or data brokering. It offers excellent client-side privacy features (e.g., anonymous result viewing) and customizable ranking algorithms to filter out SEO spam.
- **Caveat:** Requires an account tied to a real-world identity (email, payment processor). This creates a direct, legally compellable link between the user and their search activity, fundamentally breaking strict anonymity. US jurisdiction.
- **Verdict:** A premium consumer product that solves the ad-tech tracking problem, but is **unsuitable for high-risk OpSec** where anonymity from the service provider itself is a strict requirement.

### TIER 2: CONDITIONAL / ADVANCED USE

**1. Self-Hosted SearXNG**
- **Architecture:** Open-source meta-search hosted on user-controlled infrastructure.
- **Pros:** Absolute maximum control over data retention. You guarantee zero logs and no corporate entity exists to subpoena.
- **Cons:** Naive self-hosting actively destroys query anonymity. Unless the instance is explicitly configured to route all upstream requests through Tor or a trusted, no-logs VPN, the host's IP address is exposed directly to Google or Bing. Furthermore, self-hosted instances require rigorous maintenance; for example, a high-severity dependency vulnerability (CVE-2026-41066 in `lxml`) was disclosed in 2026, highlighting that unmaintained instances quickly become supply-chain liabilities.
- **Verdict:** Recommended only for advanced users who understand how to properly configure egress proxying and maintain strict, rolling update hygiene.

**2. 4get**
- **Architecture:** Lightweight, open-source meta-search proxy. Actively maintained.
- **Pros:** Built specifically to strip metadata before querying upstream providers (including SearXNG, Mojeek, and others). No JavaScript required. No accounts. No telemetry.
- **Cons:** As a meta-search engine, it remains vulnerable to upstream API throttling or sudden policy changes by Google or Bing.
- **Verdict:** An excellent, zero-configuration alternative for users who must aggregate results but refuse to leak metadata to upstream providers.

### TIER 3: CONSUMER PRIVACY ONLY (Not for High-Risk)

**1. Brave Search**
- **Reality:** Possesses a genuinely independent index, having severed reliance on Bing in 2023. It also offers "Goggles," a unique feature allowing users to apply custom, community-driven ranking rules to mitigate algorithmic manipulation and SEO spam.
- **2026 Development:** In July 2026, Brave Search was added to Chrome's global default search engine list. While this signals market validation, for high-risk users, this deep integration into a major browser's default stack inherently increases the telemetry surface and supply-chain entanglement.
- **Caveat:** US jurisdiction (Five Eyes) and a history of default telemetry opt-ins. Only acceptable if accessed in conjunction with strict browser hardening and verified telemetry opt-outs.

**2. DuckDuckGo / Startpage**
- **Reality:** Better than Google for average consumers, but fundamentally flawed for OpSec. DuckDuckGo relies heavily on Microsoft Bing alongside its own crawler. Startpage relies entirely on Google. 
- **Caveat:** Both are corporate entities subject to standard legal compulsion. Their reliance on upstream data monopolists, combined with recent feature creep (e.g., DuckDuckGo's AI summary features), creates an unacceptable supply-chain telemetry risk for strict anonymity.

---

## Notable Exclusions and Architectural Critiques

The following search engines are frequently recommended in mainstream "privacy" guides but are explicitly excluded or downgraded in this framework due to fundamental architectural or operational failures:

- **Qwant:** Frequently marketed as the premier "European privacy alternative." However, architectural audits confirm it still relies heavily on Microsoft Bing for the majority of its search results. Queries are still exposed to Microsoft's infrastructure, failing the index independence criterion.
- **Swisscows & MetaGer:** Marketed as secure, privacy-focused engines (Swiss and German, respectively). However, they are merely meta-search engines that rely on third-party indexes (primarily Bing) without the rigorous, verifiable, header-stripping proxy architecture of dedicated tools like 4get or SearXNG.
- **Ecosia:** Commendable for its environmental mission, but it relies entirely on Bing's search infrastructure. It fails the strict index independence and proxying criteria required for high-risk operational security.

---

## Protocol and Browser Interactions

Using a privacy-focused search engine alters the threat model of the broader browsing environment in specific, often overlooked ways:

1. **The Referer Header Leak:** When you click a search result, the browser typically sends the Referer header to the destination website, revealing the exact search query you used. Viable search providers must enforce Referrer-Policy: no-referrer or proxy click-throughs to prevent this metadata bleed.
2. **JavaScript Fingerprinting:** Modern search engines increasingly rely on JavaScript for anti-bot measures that double as fingerprinting mechanisms (canvas, WebGL, audio context). Providers must offer fully functional, JS-free fallbacks. 
3. **Tor Network Compatibility (Contextual):** While Tor compatibility is valuable for anonymity networks, this framework does *not* penalize a clearnet search engine for blocking or serving CAPTCHAs to Tor exit nodes. Using Tor for general clearnet browsing is widely regarded as a severe security risk due to malicious exit nodes, active targeting, and browser-level exploit vulnerabilities. Clearnet search engines should be evaluated primarily on their standalone no-logs and proxying merits, independent of Tor network behavior.

---

## Deployment and Migration Considerations

Transitioning to a privacy-focused search paradigm requires precise handling to avoid leaking historical behavioral profiles:

- **Browser Compartmentalization:** Never use your privacy-focused search engine while logged into any mainstream accounts (e.g., Google, Facebook, Amazon) in the same browser profile. Use dedicated, isolated browser containers for sensitive searches.
- **Pre-Deployment Validation Checklist:**
  1. **Network Inspection:** Use browser developer tools (Network tab) to ensure no unexpected third-party requests or unproxied upstream calls are made during a search.
  2. **Tor Compatibility Test (Conditional):** Only if your threat model requires Tor access: Access the engine via Tor Browser. If it is explicitly marketed as "Tor-friendly" but serves unsolvable CAPTCHAs, abandon it. Otherwise, evaluate its clearnet performance independently, as aggressive Tor blocking is a normal, acceptable behavior for clearnet services.
  3. **Header Verification:** Click a search result and inspect the outgoing request headers in DevTools. Verify the Referer header is empty or strictly limited to the base domain, not the full search query URL.
  4. **JavaScript Fallback Test:** Disable JavaScript entirely. Load the search engine. If core functionality breaks, it fails the client integrity baseline.

---

## A Final Word on Reality

Threat landscapes, legal jurisdictions, and protocol limitations are constant. This guide reflects the state of the industry as of December 2026.

Before migrating, operators must internalize the following:
- **The Protocol Reality:** A search query is a direct confession of intent. Even if the provider does not log it, the upstream index provider might, and the destination website you click on will see your traffic. Operate accordingly.
- **The Limits of Web Search:** For highly sensitive research, consider abandoning web search entirely. Downloading datasets and using local, offline search tools removes the network component from the threat model entirely.

**No search engine provides complete protection.** Privacy is a continuous operational practice, not a default setting you can simply toggle on.

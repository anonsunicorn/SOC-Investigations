# SOC Case 001 — Suspected SMS Phishing

**Date:** 17 December 2026 · **Scope:** Personal defensive investigation · **Status:** Triage complete; malicious behavior unconfirmed

## Executive summary

An unexpected SMS used the recipient's first name, asserted that an unspecified document was due that day, and requested review and delivery confirmation via a personalized link on `notmesi[.]com`. I investigated its public infrastructure and reputation using a redirect trace, VirusTotal, an existing urlscan.io capture, and authoritative ICANN RDAP data. The domain was only 31 days old and VirusTotal displayed a phishing tag despite zero vendor detections for the root URL. The combined evidence supports treating the message as suspected smishing, not a confirmed compromise.

**Disposition:** Do not interact with the sender or personalized link; preserve evidence, block and report the SMS, and independently verify any genuine document with the expected organization. No credential submission, malware execution, payment, or device compromise was established.

## 1. Scope and method

- Reviewed the original SMS and preserved a redacted crop (E01).
- Used WhereGoes to request the personalized link via a third-party service (E02). This was an active third-party HTTP request, not purely passive reconnaissance. Any per-recipient token could have been logged; whether that occurred is unknown.
- Reviewed a VirusTotal scan of the **root URL**, not the personalized URL (E03–E04).
- Queried existing urlscan.io records and examined an archived root-page capture (E05–E06); no new personalized URL scan was submitted there.
- Checked the ICANN registration-data lookup against registry/registrar RDAP information (E07–E08).
- No direct visit to the personalized destination, exploitation, credential testing, or scanning of unrelated infrastructure was part of this case record.

All public indicators below are defanged or masked. Evidence copies omit the recipient name, personalized path, and private device UI. The case is a personal learning exercise, not an incident from an employer's environment.

## 2. Timeline

| Date/time | Observation |
|---|---|
| 2026-11-16 05:59:05 UTC | Domain created; RDAP confirms creation and one-year registration term. |
| 2026-11-16 | TLS certificate issuance date shown in archived urlscan.io report. |
| 2026-11-18 | Existing public urlscan.io capture of the root URL. |
| 2026-12-17 08:52 CST | Unexpected SMS received. |
| 2026-12-17 approximately 08:59 CST | WhereGoes trace returned HTTP 200 and HTML for personalized path. |
| 2026-12-17 09:00:10 CST (15:00:10 UTC) | VirusTotal root-URL report; 0/93, phishing tag, new-domain categories. |
| 2026-12-17 approximately 09:05–09:06 CST | Existing urlscan.io report reviewed. |
| 2026-12-17 09:08–09:09 CST | ICANN lookup confirmed current registration details. |

Local times are taken from displayed device times and converted using Central Standard Time (UTC−06:00); approximate entries reflect observation, not necessarily exact request time.

## 3. Technical findings

| Source | Observation | Interpretation |
|---|---|---|
| SMS (E01) | First-name personalization, same-day deadline, unknown document, delivery request, opt-out language. | Multiple social-engineering signals; no verified organization or transaction. |
| WhereGoes (E02) | HTTP 200; HTML; URL remained on the supplied domain. | Server returned content. This does not establish legitimacy or rule out conditional behavior. |
| VirusTotal (E03–E04) | 0/93 detections at report time; `phishing` tag; Bitdefender `new_domain_2m`; Forcepoint ThreatSeeker newly registered websites category. | A tag and vendor detections are distinct; lack of detections is not proof of safety. Root scan cannot prove behavior of personalized path. |
| VirusTotal video | Header indicates Next.js; 33 transactions; four cookies; Cloudflare-related resources and Schema.org references. | Ordinary web infrastructure, not independent proof of malicious activity. |
| urlscan.io (E05–E06) | Nov 18 root capture, 36 transactions involving 5 IPs and 5 domains; no classification, and Google Safe Browsing no classification at review. Marketing homepage displayed the NotifyMsg brand. | Historical homepage appears to describe notification services. Neither establishes legitimacy of the SMS. |
| ICANN RDAP (E07–E08) | Created Nov 16, 2026; expires Nov 16, 2027; Namecheap registrar, Cloudflare nameservers; registration privacy, DNSSEC unsigned. | Confirms domain age of 31 days on incident date. Privacy and transfer lock are common, not evidence of wrongdoing. |

## 4. Observables / potential indicators

| Observable | Type | Confidence / use |
|---|---|---|
| `notmesi[.]com` | Domain | High confidence observed in SMS and reports; suspicious in context, not confirmed malicious globally. |
| `hxxps://notmesi[.]com/[REDACTED]` | URL pattern | High confidence observed in SMS; recipient-specific path withheld. Not an exact indicator. |
| `(224) 864-XXXX` | Sender (masked) | Observed sender; may be spoofed or reassigned. Do not attribute the operator to this number. |
| `172.67.167[.]32` | Cloudflare edge IPv4 | Observed in VirusTotal and archived scan; shared edge service, not a verified attacker origin or standalone block indicator. |
| `188.114.96[.]3` | Cloudflare edge IPv4 | Current A record shown in URLScan at review; same caveat. |
| `dimitris.ns.cloudflare[.]com`, `serenity.ns.cloudflare[.]com` | Authoritative nameservers | Observed RDAP infrastructure. Shared service; do not block as IOCs. |

## 5. Assessment and rationale

**Triage severity:** High-risk interaction; **confidence:** Moderate that the SMS is deceptive or potentially phishing. **Confirmed malicious activity:** No. **Confirmed impact:** None established.

The compelling signals are the unsolicited and urgent message, ambiguous request, unknown sender, newly registered domain, and phishing tag. Countervailing observations include zero root-URL vendor detections and no URLScan or Safe Browsing classification. HTTPS, a professional-looking homepage, standard JavaScript, cookies, Cloudflare, and private domain registration are not proof of either legitimacy or abuse.

Alternative hypothesis: a real messaging platform was used to send an unsolicited or misleading notification. The investigation did not determine the actual destination content for the personalized recipient or establish what information it requests. The identity, motive, hosting origin, and scope of the sender remain unknown. No message-specific data beyond the redacted evidence has been published.

## 6. Containment and reporting (recommended, not verified complete)

1. Do not reply, call the sender, or follow the link; preserve the original privately.
2. Independently contact any organization expected to send documents, via an already-known official channel.
3. Report the SMS in the messaging app and forward it privately to **7726 (SPAM)**.
4. Report suspected abuse to Namecheap at **abuse@namecheap.com**, using the original screenshot and full URL privately as appropriate. Label it suspected, not proven.
5. If credentials or financial details were entered, use the legitimate service to secure the account, revoke sessions, enable MFA, and monitor or contact the financial institution as appropriate. This is conditional guidance, not an observed breach.
6. Do not broadly block Cloudflare IPs or nameservers; document as shared infrastructure.

## 7. Evidence and reproducibility

All images below are cropped, sanitized derivatives of the recipient's screenshot or screen-recording frames; they are not original forensic exhibits. Full originals and personalized token stay private. The files are referenced in the included evidence manifest with SHA-256 hashes of the **sanitized copies**, not of originals. No claim of formal chain of custody is made.

| ID | Evidence | Contents |
|---|---|---|
| E01 | [Original SMS crop](evidence/E01_sms_redacted.png) | Message text, recipient name and token removed. |
| E02 | [WhereGoes response](evidence/E02_wheregoes_redacted.png) | HTTP 200 and HTML, token removed. |
| E03 | [VirusTotal overview](evidence/E03_virustotal.png) | Root URL, tag, report time and detection ratio. |
| E04 | [VirusTotal details](evidence/E04_virustotal_details.png) | Vendor classification and submission history. |
| E05 | [Archived urlscan.io summary](evidence/E05_urlscan_summary.png) | Network observations and verdict. |
| E06 | [Archived homepage](evidence/E06_urlscan_homepage.png) | Root website appearance. |
| E07 | [ICANN RDAP registration](evidence/E07_icann_registration.png) | Nameservers, dates, status. |
| E08 | [ICANN registrar details](evidence/E08_icann_registrar.png) | Registrar and abuse contact. |

<details>
<summary>Redacted SMS and reputation evidence</summary>

![Redacted SMS](evidence/E01_sms_redacted.png)

![VirusTotal report](evidence/E03_virustotal.png)

![Authoritative registration record](evidence/E07_icann_registration.png)

</details>

## 8. Skills demonstrated and lessons

- Phishing triage and social-engineering analysis
- Domain registration and DNS/RDAP research
- Reputation and archived-web-capture correlation
- Distinction between observations, hypotheses, and confirmed indicators
- Defanging, evidence redaction, and risk-based response

The biggest lesson is that a clean reputation score is not an all-clear, and third-party scanners may make real requests. In a future case, start with existing reports and domain records, then consider an authorized isolated analysis environment only if necessary. Avoid sending personalized token URLs to public services.

## References

- Primary case observations: included evidence images and privately retained screen recordings captured 17 December 2026.
- [VirusTotal URL object reference](https://docs.virustotal.com/reference/url-object) — distinction between tags, results and URL scope.
- [urlscan.io search documentation](https://urlscan.io/docs/search/) — searching existing scan records.
- [ICANN Lookup FAQs](https://lookup.icann.org/en/faq) — authoritative RDAP lookup methodology.
- [Cloudflare IP documentation](https://developers.cloudflare.com/fundamentals/concepts/cloudflare-ip-addresses/) — shared edge addresses.
- [FTC guidance for reporting spam SMS](https://consumer.ftc.gov/articles/how-recognize-and-report-spam-text-messages).
- [Namecheap abuse reporting instructions](https://www.namecheap.com/support/knowledgebase/article.aspx/9196/5/how-and-where-can-i-file-abuse-complaints/).

**Publication note:** This is a sanitized educational portfolio case. It is not a claim that any named provider or domain owner committed a crime. No account compromises or confirmed phishing payloads were established.

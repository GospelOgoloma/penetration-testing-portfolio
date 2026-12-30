# GitHub.com Reconnaissance Report

**Target:** `github.com`  
**Assessment period:** 18–29 December 2026  
**Assessment type:** Passive reconnaissance and limited HTTP observation

## 1. Summary

This project documents a structured reconnaissance exercise against `github.com`, a target listed in the GitHub Bug Bounty programme. The work combined domain-registration and DNS research, certificate-transparency analysis, subdomain enumeration, technology profiling and limited observation of the primary website over HTTP.

The exercise produced a large candidate-hostname dataset and several useful correlations between public sources. It also highlighted an important distinction: a name appearing in a certificate or enumeration result does not prove that the host is live, operated by GitHub or eligible for testing.

This is a reconnaissance report, not a completed penetration test. No vulnerability-testing phase was carried out and no vulnerability is claimed.

## 2. Scope

The primary target was `https://github.com/`, which was listed in the GitHub Bug Bounty programme when the scope was reviewed during the assessment.

The programme contains exclusions and requires researchers to test only sites known to be operated by GitHub. Therefore, discovered subdomains and third-party-hosted services were treated as leads for further scope review, not as automatic test targets.

Direct HTTP activity was limited to the primary `github.com` domain. No credentials were entered, and no login, password-reset or authentication form was submitted.

Programme references: [Scope](https://bounty.github.com/scope) · [Rules](https://bounty.github.com/rules.html) · [Targets](https://bounty.github.com/targets) · [Ineligible submissions](https://bounty.github.com/ineligible)

## 3. Tools and approach

| Tool or source | Use in this assessment |
|---|---|
| WHOIS and ICANN Lookup | Reviewed registrar, registration dates, domain statuses and nameserver information. |
| `nslookup` and `dig` | Queried DNS records through public recursive resolvers. |
| DNSRecon 1.6.3 | Collected DNS information and candidate names from its supported enumeration sources. |
| crt.sh | Reviewed certificate-transparency records for names associated with the GitHub namespace. |
| Subfinder 2.17.0 | Collected candidate subdomains and retained source attribution in JSON Lines (JSONL) output, with one JSON object per line. |
| Amass 5.1.3 | Performed passive name enumeration and exported discovered names. |
| BuiltWith | Reviewed a third-party technology profile as supporting intelligence. |
| WhatWeb 0.6.4 and `curl` | Observed the primary site's HTTP response and selected headers. |
| Burp Suite | Inspected normal browser-generated requests to the primary domain. |

The classification depends on the activity performed, not just the tool. DNS lookups and third-party dataset reviews were passive from the target-interaction perspective. WhatWeb, `curl` and browser traffic generated direct HTTP requests and were treated as active observations.

## 4. Findings

### Domain registration and DNS

WHOIS and ICANN Lookup identified MarkMonitor Inc. as the registrar. The domain creation date recorded was 9 October 2007, with an expiry date of 9 October 2028. Registration-protection statuses included `clientDeleteProhibited`, `clientTransferProhibited` and `clientUpdateProhibited`. The observed nameservers belonged to NSONE and AWS.

DNS queries returned A records `140.82.121.3` and `140.82.121.4`. Their PTR records returned load-balancer-style names under `github.com`. The MX record pointed to Microsoft's mail-protection service. TXT, CAA, SOA and other DNS records were also reviewed. The tested apex AAAA queries returned no answer from the resolvers used; this does not establish that GitHub has no IPv6 infrastructure.

### Certificate and hostname discovery

The crt.sh export contained 1,225 certificate records. Analysis identified 141 distinct identities in the `github.com` namespace: 118 non-wildcard identities, including the apex, and 23 wildcard identities.

The saved Subfinder output contained 52,841 unique hostnames. Most records were attributed to the `crtname` source. The source attribution was not treated as independent confirmation of every hostname. Amass also returned a names-only list, which did not establish whether each name resolved or hosted a live service.

A combined inventory was produced to compare certificate identities with DNSRecon record owners. Wildcard certificate entries were kept distinct from exact hostnames because a wildcard certificate does not prove that every matching name exists.

### DNS relationships and technology intelligence

DNSRecon identified several DNS relationships, including GitHub Pages aliases and names pointing to third-party cloud or hosting providers. These relationships were useful for understanding the breadth of the namespace, but a vendor CNAME alone does not prove service ownership, operational purpose or permission to test the destination.

BuiltWith's profile reported a broad set of technologies across the domain profile. It may include subdomains, embedded resources and historical detections, so it was used as supporting intelligence rather than proof that every listed technology runs on the main GitHub application.

### HTTP observations

WhatWeb and `curl` returned successful HTTP responses from the primary domain. The observed response included security-related headers such as HSTS, Content Security Policy, `X-Frame-Options` and `X-Content-Type-Options`. The homepage also set several cookies with differing attributes. The absence of `HttpOnly` on one cookie was not treated as a vulnerability by itself.

Burp Suite was used to inspect normal unauthenticated browser traffic to `github.com`, including homepage and login-page resources. The requests observed were GET requests. No credentials or forms were submitted, and no authentication flow was completed.

### Observation register

The following register records the principal observations from the reconnaissance exercise. Each identifier refers to an individual observation; the IDs are not vulnerability identifiers or severity ratings.

| Observation ID | Recorded observation |
|---|---|
| `WHOIS-REG-001` | WHOIS subject was `github.com`. |
| `WHOIS-REG-002` | Domain creation date: 9 October 2007. |
| `WHOIS-REG-003` | Domain record updated: 7 September 2026. |
| `WHOIS-REG-004` | Expiry date: 9 October 2028. Registry WHOIS and registry RDAP fields showed 18:20:50 UTC, while a separate registrar response field displayed 00:00:00 UTC. |
| `WHOIS-REG-005` | Registrar identified as MarkMonitor Inc. |
| `WHOIS-REG-006` | Registrar IANA ID: 292. |
| `WHOIS-REG-007` | Multiple WHOIS expiry fields showed the same date with a difference in time-field normalisation. |
| `WHOIS-STATUS-001` | Domain status: `clientDeleteProhibited`. |
| `WHOIS-STATUS-002` | Domain status: `clientTransferProhibited`. |
| `WHOIS-STATUS-003` | Domain status: `clientUpdateProhibited`. |
| `WHOIS-DNS-001` | Eight nameservers identified across NSONE and AWS families. |
| `WHOIS-DNS-002` | Domain reported as unsigned for DNSSEC. |
| `WHOIS-RDAP-001` | ICANN Lookup displayed the registry RDAP object; separate successful retrieval from the registrar was not established. |
| `WHOIS-RDAP-002` | Verisign registry RDAP information was displayed. |
| `WHOIS-RDAP-003` | MarkMonitor RDAP endpoint was listed, but a separate successful response was not established. |
| `WHOIS-RDAP-004` | Registry RDAP database update timestamp: 19 December 2026, 13:56:50 UTC. |
| `WHOIS-NS-001` | MarkMonitor reported the nameservers as active and recorded the last nameserver change as 20 July 2020. |
| `DNS-A-001` | Apex A-record answers included `140.82.121.3` and `140.82.121.4`. |
| `DNS-PTR-001` | `140.82.121.3` mapped to `lb-140-82-121-3-fra.github.com`. |
| `DNS-PTR-002` | `140.82.121.4` mapped to `lb-140-82-121-4-fra.github.com`. |
| `DNS-PTR-003` | Forward-confirmed reverse DNS checks resolved both PTR names back to their corresponding IP addresses. |
| `DNS-NS-001` | Eight NSONE and AWS nameserver records were observed. |
| `DNS-MX-001` | MX record pointed to `github-com.mail.protection.outlook.com`. |
| `DNS-TXT-001` | Twenty-four TXT records were reported in one query context, including SPF and domain-verification strings. |
| `DNS-TXT-002` | TXT responses were truncated over UDP and retried over TCP during `nslookup` and Dig queries. |
| `DNS-CAA-001` | Seven CAA records were observed, identifying permitted certificate authorities. |
| `DNS-CAA-002` | Wildcard CAA entries included DigiCert, Let's Encrypt and Sectigo; GlobalSign appeared under the ordinary `issue` entries only. |
| `DNS-SOA-001` | NSONE SOA values were recorded. |
| `DNS-SOA-002` | AWS SOA values were recorded. |
| `DNS-SOA-003` | NSONE and AWS SOA responses showed different serials and timers; no misconfiguration was inferred from this alone. |
| `DNS-SRV-001` | `_sipfederationtls._tcp.github.com` pointed to `sipfed.online.lync.com` on port 5061. |
| `DNS-DMARC-001` | A DMARC TXT policy was observed at `_dmarc.github.com`. |
| `DNS-DNSSEC-001` | No DNSKEY or DS records were returned in the queried context, consistent with the unsigned delegation status. |
| `DNS-DNSSEC-002` | RRSIG queries returned SERVFAIL with EDE 22/23; this result was inconclusive on its own. |
| `DNS-AAAA-001` | No apex AAAA answer was returned in the tested resolver context; this does not prove an absence of IPv6 infrastructure. |
| `DNS-SPF-001` | The apex SPF record referenced Microsoft, Google, Zendesk, Salesforce, Mailchimp, Marketo and SendGrid, and ended in `~all`. |
| `DNSR-ENUM-001` | DNSRecon standard enumeration was run with certificate-transparency and search-engine options; direct recursion and BIND-version checks were disabled. |
| `DNSR-RUN-001` | DNSRecon run on 21 December 2026 at 17:48:53 (+0100). Bing was unreachable and crt.sh timed out or returned 502 errors. |
| `DNSR-RUN-002` | DNSRecon run on 21 December 2026 at 18:08:43 (+0100) completed its certificate/name enumeration. |
| `DNSR-COUNT-001` | The later DNSRecon run reported 202 records in total. This was a tool record count, not a count of unique live hosts. |
| `DNSR-CNAME-001` | Selected hostnames pointed to `github.github.io`, indicating GitHub Pages alias relationships. |
| `DNSR-CNAME-002` | Multiple hostnames pointed to `glb-db52c2cf8be544.github.com`. |
| `DNSR-CNAME-003` | Multiple hostnames pointed to `redirect.github.com`; an HTTP redirect was not independently confirmed. |
| `DNSR-CNAME-004` | Selected hostnames pointed to Azure Front Door and Azure App Service hostname families. |
| `DNSR-CNAME-005` | Marketo, Adobe Campaign, Seismic and CloudFront-related CNAME relationships were observed. |
| `DNSR-A-001` | Selected address groups for `ws.*`, docs, help, atom-installer, mailing and pkg hostnames were recorded. |
| `DNSR-A-002` | `jobs.github.com` returned `0.0.0.0`; the cause was not established. |
| `DNSR-SRV-001` | DNSRecon reported `_sipfederationtls._tcp.github.com` pointing to `sipfed.online.lync.com` on port 5061, with address `52.112.124.11` in its output. |
| `DNSR-TXT-001` | DNSRecon reported the `_dmarc.github.com` policy with `p=quarantine`, `sp=reject`, `pct=100` and `fo=1`. |
| `CT-CSV-001` | The crt.sh CSV contained 1,225 certificate records and 1,225 unique certificate IDs. |
| `CT-ID-001` | Analysis identified 141 distinct namespace identities: 118 non-wildcard identities, including the apex, and 23 wildcard identities. |
| `CT-INV-001` | The combined certificate and DNSRecon inventory contained 144 rows. |
| `SUBFINDER-001` | Subfinder output contained 52,841 valid JSONL records and unique hostnames. |
| `SUBFINDER-SRC-001` | The `crtname` source accounted for 52,531 attributions; source counts overlapped and were not independent confirmations. |
| `SUBFINDER-CORR-001` | Comparison identified 119 overlaps and 52,722 names absent from the earlier comparison set. |
| `AMASS-001` | Amass v5.1.3 enumeration was performed using `amass enum -d github.com`, with passive behaviour as the default. |
| `AMASS-002` | Amass names-only export was produced; it did not provide source attribution or live-host status. |
| `BUILTWITH-001` | BuiltWith reported 403 live technologies in its domain-wide profile; this was not a verified count for the primary website alone. |
| `BUILTWITH-002` | NSONE/Route 53 and Microsoft email-provider signals were correlated with DNS observations. |
| `BUILTWITH-003` | Selected CloudFront and Azure signals were correlated with DNS CNAME patterns. |
| `WHATWEB-HTTP-001` | WhatWeb received HTTP 200 from the primary domain. |
| `WHATWEB-NET-001` | WhatWeb reported target IP address `140.82.121.3`. |
| `WHATWEB-NET-002` | WhatWeb's country plugin reported the United States; this was treated only as a geolocation hint. |
| `WHATWEB-COOKIE-001` | WhatWeb detected `_gh_sess`, `_octo` and `logged_in` cookies. |
| `WHATWEB-COOKIE-002` | WhatWeb identified `_gh_sess` and `logged_in` as HttpOnly. |
| `WHATWEB-SEC-001` | HSTS header detected. |
| `WHATWEB-SEC-002` | Content Security Policy header detected; `curl` later captured its full value. |
| `WHATWEB-SEC-003` | `X-Frame-Options` header detected. |
| `WHATWEB-SEC-004` | `X-XSS-Protection` value detected as `0`. |
| `WHATWEB-SEC-005` | `X-Content-Type-Options` and `Referrer-Policy` header names detected. |
| `WHATWEB-TECH-001` | HTML5 and JavaScript module/import-map indicators detected. |
| `WHATWEB-TECH-002` | `/opensearch.xml` reference detected. |
| `CURL-HTTP-001` | HTTP/2 200 response observed for the primary-domain GET request. |
| `CURL-SEC-001` | HSTS specified a one-year duration with `includeSubDomains` and `preload` directives. |
| `CURL-SEC-002` | Full CSP value captured, including `default-src 'none'`. |
| `CURL-SEC-003` | `X-Frame-Options: deny` and CSP `frame-ancestors none` were observed. |
| `CURL-SEC-004` | `X-Content-Type-Options: nosniff` was observed. |
| `CURL-SEC-005` | `X-XSS-Protection: 0` was observed. |
| `CURL-SEC-006` | Referrer policy observed as `strict-origin-when-cross-origin`. |
| `CURL-COOKIE-001` | `_gh_sess` had Secure, HttpOnly and SameSite=Lax attributes; it was host-only and a session cookie. |
| `CURL-COOKIE-002` | `_octo` had Secure and SameSite=Lax attributes, was domain-scoped and did not have HttpOnly. |
| `CURL-COOKIE-003` | `logged_in` had Secure, HttpOnly and SameSite=Lax attributes and was domain-scoped. |
| `BURP-HIST-001` | Four in-scope GET requests returned HTTP 200: two intentional homepage requests, `/manifest.json` and `/opensearch.xml`. |
| `BURP-LOGIN-001` | `GET /login` returned HTTP 200 with `Cache-Control: no-store`. |
| `BURP-LOGIN-002` | The login page contained a form configured to submit to `POST /session`; the form was not submitted. |
| `BURP-WEBAUTHN-001` | The browser fetched the same-origin `/u2f/login_fragment` resource, which returned HTTP 200. |
| `BURP-WEBAUTHN-002` | WebAuthn configuration showed RP ID `github.com`, required user verification, a 60-second timeout, an empty `allowCredentials` list and conditional mediation. |
| `BURP-WEBAUTHN-003` | Conditional and explicit passkey form structures were observed; no passkey ceremony was completed. |

These observations document the results of the tools and sources used. They do not establish that every discovered hostname is live, operated by GitHub or eligible for testing.

## 5. Interpretation and limitations

The most important part of this exercise was correlating data while respecting what each source can and cannot prove:

- Certificate-transparency records identify certificate names; they do not confirm live DNS or a working application.
- Subdomain-enumeration results are candidate names, not a verified asset register.
- DNS records and hostname labels do not establish physical server location or application purpose.
- A third-party CNAME does not by itself establish ownership or testing permission.
- A technology-profile result is not necessarily specific to the primary website.
- The presence of a security header is an observation, not proof that the whole application is secure.

The `evidence` folder contains the WHOIS, ICANN Lookup, `nslookup`, `dig` and DNSRecon outputs, the crt.sh CSV export, the Subfinder JSONL output and the combined hostname inventory. The four registration and DNS text files are formatted records of the outputs supplied during the assessment; they are not byte-for-byte terminal exports.

## 6. Conclusion

The assessment built a substantial candidate-hostname dataset, documented core registration and DNS information, correlated selected infrastructure relationships and captured limited HTTP observations of the primary website.

The work demonstrates a structured, scope-conscious reconnaissance process and careful interpretation of public technical data. It does not establish that every discovered hostname is active or in scope, and it does not represent a completed vulnerability assessment. Any future testing should begin with a fresh review of the programme rules and confirmation that the specific asset is operated by GitHub and eligible for testing.

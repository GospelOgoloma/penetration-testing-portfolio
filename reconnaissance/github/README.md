# GitHub.com Reconnaissance

A practical reconnaissance project focused on understanding the public-facing footprint of `github.com` and documenting findings without treating every discovered hostname as a live or testable asset.

**Target:** `github.com`  
**Assessment period:** 18–29 December 2026  
**Work covered:** Passive reconnaissance and limited, controlled HTTP observation of the primary domain.

## Start here

Read **[Report](Report.md)** for the objective, scope, tools, main findings and limitations.

## Work carried out

- Reviewed the GitHub Bug Bounty programme scope and rules.
- Collected domain-registration and DNS information.
- Used certificate-transparency and subdomain-enumeration sources to identify candidate hostnames.
- Compared and correlated results from different sources.
- Reviewed third-party technology-profile information.
- Performed limited HTTP fingerprinting and inspected normal browser-generated requests to `github.com`.

## Main results

- Recorded domain-registration, nameserver, mail and other DNS observations.
- Analysed 1,225 certificate records from crt.sh.
- Collected 52,841 unique candidate hostnames from the saved Subfinder output.
- Produced a consolidated hostname inventory for comparison.
- Recorded selected HTTP response and browser-traffic observations for the primary domain.

These figures describe collected data, not confirmed live services. Certificate names and discovered hostnames were not treated automatically as GitHub-operated or eligible targets.

## Supporting evidence

The `evidence` folder contains the outputs and data used to support the report:

- [WHOIS output](<evidence/WHOIS output.txt>) — domain registration and registrar information.
- [ICANN Lookup output](<evidence/ICANN Lookup output.txt>) — registry RDAP and domain-status information.
- [`nslookup` output](<evidence/nslookup output.txt>) — DNS answers from Cloudflare and Quad9.
- [Dig output](<evidence/dig output.txt>) — focused DNS queries and response details.
- [DNSRecon output](<evidence/DNSRecon output.txt>) — DNS enumeration results.
- [crt.sh results](<evidence/crt.sh results.csv>) — certificate-transparency export.
- [Subfinder results](<evidence/Subfinder results.jsonl>) — JSON Lines output, with one JSON object per line and source attribution.
- [Combined hostname inventory](<evidence/Combined hostname inventory.csv>) — a derived comparison of certificate and DNSRecon identities.

The WHOIS, ICANN Lookup, `nslookup` and Dig text files are formatted records of the outputs supplied during the assessment, not byte-for-byte terminal exports.

## Scope and limitations

The work was limited to reconnaissance. Direct HTTP observations were restricted to the primary `github.com` domain. No credentials were submitted and no dedicated vulnerability-testing phase was completed. Discovery of a hostname does not establish that it is live, operated by GitHub or in scope. The programme scope and rules must be checked again before any further testing.

## Official programme references

- [GitHub Bug Bounty scope](https://bounty.github.com/scope)
- [Rules of Engagement](https://bounty.github.com/rules.html)
- [Targets](https://bounty.github.com/targets)
- [Ineligible submissions](https://bounty.github.com/ineligible)

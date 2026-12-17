
# Scope and Authorisation

## 1. Programme Information

- **Organisation:** GitHub
- **Programme:** GitHub Bug Bounty Programme
- **Programme website:** https://bounty.github.com/
- **Submission platform:** HackerOne
- **Date of initial verification:** 15 December 2026

## 2. Official Programme References

The following official resources were reviewed during the initial scope verification:

- [Programme Scope](https://bounty.github.com/scope.html)
- [Programme Targets](https://bounty.github.com/targets)
- [Rules of Engagement](https://bounty.github.com/rules)
- [Ineligible Submissions](https://bounty.github.com/ineligible.html)

These resources must be checked again before any new testing activity where the applicable scope or rules may have changed.

## 3. Selected Target

- **Organisation:** GitHub
- **Primary domain:** `github.com`
- **Target selection:** GitHub.com is listed in the official programme scope.

This case study focuses on the publicly accessible information and attack surface associated with the selected target.

The selection of `github.com` does not automatically authorise testing of every related domain, subdomain, application, service or infrastructure component.

Each asset must be checked against the current programme scope and ownership requirements before active testing.

## 4. Programme Scope Boundaries

The programme lists several in-scope domains and standalone products.

However, this case study is initially limited to `github.com`.

The following conditions apply:

- Only assets covered by the current programme scope may be considered for testing.
- Explicitly excluded subdomains must not be tested.
- Third-party-operated services must not be tested merely because they are hosted on a GitHub subdomain.
- Other domains and products listed in the programme are not automatically included in this case study.
- Newly discovered assets must be checked against the official scope before any active testing.

## 5. Permitted Research Activities

The initial exercise will focus on passive reconnaissance.

This may include collecting and analysing publicly available information without directly probing the target systems.

Active reconnaissance will only be considered after verifying that:

- The specific asset is in scope.
- The asset is operated by GitHub.
- The proposed technique is permitted by the programme rules.
- The activity can be performed without causing disruption or affecting other users.

The programme's permission to use automated tools does not permit excessive traffic or unrestricted scanning.

## 6. Restrictions and Safety Conditions

The following restrictions apply:

- No denial-of-service or volumetric attacks.
- No spam or excessive automated requests.
- No large-scale vulnerability scanning or scraping that produces excessive traffic.
- No social engineering, phishing or physical attacks.
- No testing against repositories or organisations that I do not own.
- No intentional access to other users' private or personally identifiable information.
- No disruption, modification or compromise of data that does not belong to me.

If a possible exposure of private information is discovered, investigation must stop at the point necessary to report it safely.

## 7. Ineligible Findings

Findings must be assessed against GitHub's published ineligible submissions list.

A tool output, exposed service, public record or technical observation must not automatically be described as a vulnerability.

Any potential finding must be evaluated for actual security impact and programme eligibility.

## 8. Reporting and Disclosure

Vulnerability reports must be submitted through the programme's designated reporting platform.

Details of a reported vulnerability must not be publicly disclosed while GitHub is investigating it and before the fix is publicly available.

GitHub may also request a delay in publication to protect users.

Public documentation of general reconnaissance methods and non-sensitive observations must not disclose confidential vulnerability details.

## 9. Scope Review History

| Review Date | Review Activity | Result |
|---|---|---|
| 15 December 2026 | Initial review of programme scope, targets, rules and ineligible findings | Completed |

Additional reviews will be recorded here when the programme scope, selected assets or planned testing activities change.

## 10. Verification Status

**Initial programme verification:** Completed.

**Selected target:** `github.com`.

**Current project phase:** Preparation for passive reconnaissance.

**Active reconnaissance:** Not yet authorised for any specific asset by this project document. Each proposed activity requires a separate scope and rules check.

This document records the programme requirements reviewed for this case study. It does not replace GitHub's official programme rules or independently grant authorisation.

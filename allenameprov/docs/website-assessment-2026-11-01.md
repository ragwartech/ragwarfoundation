# Allen AME Providence — Website Assessment and Modernization Proposal
Date: 2026-11-01
Status: Initial public-site review; no administrator access or production changes.
Sponsor discussion: Rev. Janine A. Dailey. Implementation requires church approval and coordination with current website creator.

## Scope and evidence
Reviewed public pages: https://allenameprovidence.org/ ; /our-history/ ; /our-leaders/ ; /news-events/.
This is a content/UX reconnaissance, not an authenticated security, accessibility, performance, or source-code audit.

## Findings and proposed fixes
| Priority | Observation | Recommended fix | Acceptance criteria |
|---|---|---|---|
| P0 | News & Events labels July/August 2025 events as upcoming (reviewed Nov 2026). | Archive past events; create dated event workflow and assign editor. | Upcoming section contains only future events; event owner can publish independently. |
| P0 | Homepage says 174 years of history; history page says founded 1877 and references 144 years. These conflict. | Confirm founding date against church records and use a single verified timeline. | All pages use approved founding year and consistent anniversary language. |
| P1 | Homepage copy includes 'Workship Services', 'Every Sunday's', and 'Children’s Church School (ages 3+'. | Proofread and correct copy, punctuation and heading structure. | Editorial checklist passes on all main pages. |
| P1 | Many ministry calls to action appear to route to the same generic destination. | Create ministry-specific detail/contact paths; test all links. | Every CTA reaches relevant, maintained information. |
| P1 | Watch Live goes to Facebook; donation goes to Givelify. | Validate destinations, mobile behavior, fallback text, and authorized ownership. | Links work on mobile and desktop; donation identity verified. |
| P1 | Contact form requests personal details. | Verify delivery, spam defense, privacy notice, retention, and access controls without submitting sensitive test data. | Authorized test messages deliver; privacy and retention approved. |
| P1 | Site platform/hosting and access control not verified. WordPress is plausible (WordPress image CDN observed), not confirmed. | Ask creator for CMS, host, registrar, DNS, theme/plugins, backups, deployment and account ownership. | Written technical inventory and recovery plan. |
| P2 | Content freshness and visitor journey could be improved. | Add clear Plan Your Visit, current service schedule, events, ministries, mobile-friendly contact and volunteer paths. | First-time visitor can find time, directions, parking and contact within two taps. |
| P2 | Accessibility, SEO, security and performance not formally measured. | Run Lighthouse, axe/WCAG 2.2 AA review, Search Console review and authorized vulnerability assessment. | Baseline metrics and prioritized remediation tickets recorded. |

## Implementation phases
1. Discovery (week 1): meet site creator and pastor; verify CMS, credentials ownership, scope, backups, domain, publishing workflow. No credential sharing by email.
2. Stabilize (weeks 1–2): approve corrections, fix dated events and broken CTAs, verify forms, backup and rollback.
3. Improve (weeks 3–4): simplify navigation and mobile UX; publish visitor and ministry journeys; add editorial process.
4. Maintain (ongoing): monthly content check, quarterly accessibility/security reviews, backup restoration test, analytics with privacy protections.

## Questions for the current creator
- Is the site WordPress? If so, what hosting provider, theme, builder and plugins are used?
- Who owns the domain, DNS, hosting, admin accounts, licenses and backups?
- Are staging, version control, automated backups, restores and updates configured?
- Who manages content, events, contact submissions and donation/live-stream links?
- Are there contracts, recurring fees, design assets or maintenance commitments?
- Can Ragwar Foundation receive least-privilege staging/editor access after church approval?

## Governance and workload boundaries
Project: Ragwar Foundation / Allen AME Providence.
Suggested workstreams: discovery, content accuracy, UX/accessibility, security/operations, ministry engagement.
Pastor/church leadership approves content and budget. Existing creator participates in handoff and technical review.
Do not change DNS, hosting, production site, donation/payment setup, user accounts or sensitive records without written authorization, backup, test plan and rollback.
Avoid collecting pastoral care or prayer-request details in third-party AI tools without explicit consent and an approved privacy design.

## Proposed measurable outcomes (targets, not baselines)
- 100% of published upcoming events future-dated or clearly marked as past.
- 100% of critical navigation, giving, livestream and contact journeys tested.
- 0 unresolved critical/high findings from authorized security review before launch.
- WCAG 2.2 AA issues documented and critical blockers remediated.
- Named content owner and monthly content review cadence established.

## Next decision
Obtain approval for discovery and a technical walkthrough with the current site creator before choosing WordPress remediation versus a rebuild.

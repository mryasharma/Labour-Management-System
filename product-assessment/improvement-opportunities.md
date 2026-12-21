# Code0 — Product Improvement Opportunities

The opportunities below are hypotheses derived from the developer's reported friction and common repository-onboarding needs. Priority is an initial assessment and should be refined through user research and technical validation.

## Prioritization method

- **Impact:** How much the improvement could reduce friction or help developers reach core Code0 value.
- **Feasibility:** An initial estimate of implementation complexity, not a confirmed engineering estimate.

| # | Opportunity | Problem addressed | Impact | Feasibility | Initial priority |
|---:|---|---|---|---|---|
| 1 | Guided GitHub repository onboarding | Developers may be unsure how to move from a repository URL to a usable local workspace and add it to Code0. | High | Medium | P0 |
| 2 | Token-expiry detection and re-authentication | Expired or invalid credentials interrupt the workflow and leave developers uncertain how to recover. | High | Medium | P0 |
| 3 | Connection health panel | Developers lack a clear view of whether authentication, repository access, and the Code0 connection are healthy. | High | Medium | P0 |
| 4 | Actionable connection diagnostics | Generic connection failures do not tell users what failed or what action to take next. | High | Medium | P0 |
| 5 | Retry and resume for interrupted onboarding/indexing | A failed attempt may force developers to repeat steps or wait without knowing what has completed. | High | Medium | P1 |
| 6 | Repository access pre-check | Private, unavailable, or insufficiently authorised repositories can fail after the user has already started setup. | High | Medium | P1 |
| 7 | Clear indexing progress and status | Users need to know whether a repository is still being processed, complete, or blocked. | High | Medium | P1 |
| 8 | Large-repository onboarding guidance | Large codebases can take time to prepare; users need expectations and scope controls. | Medium | Medium | P1 |
| 9 | Recent workspace and repository history | Developers repeatedly working across repositories need a quick way to return to known projects. | Medium | High | P2 |
| 10 | In-product troubleshooting checklist | Users need contextual steps for common setup, authentication, permissions, and network problems. | Medium | High | P2 |
| 11 | Onboarding feedback / diagnostics export | Support and product teams need reproducible context when a user reports a failed setup. | Medium | Medium | P2 |
| 12 | Clear distinction between clone, open-folder, and add-to-Code0 steps | Developers can conflate Git cloning with registering an existing local workspace in the extension. | Medium | High | P2 |

## Three strongest opportunities

1. **Guided Repository Onboarding** — addresses the first critical step and reduces confusion around URL, clone, local folder, and workspace registration.
2. **Smart Session Recovery** — addresses authentication expiry and avoids losing momentum when credentials become invalid.
3. **Connection Health and Diagnostics** — makes failures explainable and gives developers a concrete next action.

## Notes on evidence

The reported slow/difficult URL workflow, token expiry, and inability to connect are firsthand observations supplied by the developer. Other entries are product hypotheses to investigate. They must not be presented as verified Code0 defects without reproducing them or gathering additional user evidence.

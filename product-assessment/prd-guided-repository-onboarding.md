# Product Requirements Document — Guided Repository Onboarding

**Product:** Code0 VS Code Extension  
**Feature:** Guided Repository Onboarding  
**Status:** Proposal for assessment  
**Author:** Yash Sharma

## 1. Problem statement

Developers starting from a GitHub repository URL can be uncertain about the steps required to make the project available inside Code0. Remote repository access, local cloning, opening a workspace, and adding that workspace to the extension are distinct actions. Confusion or failure at these steps delays the developer's first useful interaction with Code0.

This proposal is motivated by the developer's reported difficulty getting a repository from a URL into a usable workspace. The underlying cause has not yet been independently established.

## 2. Objectives

- Make the repository-to-workspace path understandable.
- Detect common setup problems before the user waits for project processing.
- Guide users to a supported local workspace.
- Provide useful recovery instructions when a step fails.

### Non-goals

- Replacing Git or the user's preferred Git client.
- Bypassing repository access controls.
- Storing GitHub passwords or personal access tokens in the extension.
- Automatically downloading arbitrary repositories without user consent.

## 3. Target personas

### Persona A — First-time Code0 developer

A developer who has a GitHub URL but is unfamiliar with Code0's expected local workspace setup.

### Persona B — Returning developer

A developer who already cloned repositories locally and wants to add another project quickly.

## 4. User stories

- As a new user, I want to paste a repository URL and see the correct next step so I can start without guessing.
- As a user with an existing local clone, I want to select its folder directly instead of cloning it again.
- As a user with a private repository, I want a clear access/authentication explanation before setup continues.
- As a user whose setup fails, I want a specific reason and recovery action.
- As a user, I want to know when the workspace is ready.

## 5. Functional requirements

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-01 | Accept a GitHub repository URL | Must | Valid URL is recognised; malformed URL receives inline guidance. |
| FR-02 | Explain remote URL vs local folder | Must | User sees that Code0 needs an accessible local workspace if that is the supported flow. |
| FR-03 | Offer existing local folder selection | Must | User can choose a local checkout without repeating clone steps. |
| FR-04 | Validate local folder selection | Must | Missing folder or non-repository selection receives an actionable message. |
| FR-05 | Explain authentication/access issues | Must | Access failure is distinguished from malformed URL and network failure where technically possible. |
| FR-06 | Show setup progress | Should | User can see the current step and whether it is still running. |
| FR-07 | Provide retry or resume | Should | Retry does not unnecessarily repeat completed safe steps. |
| FR-08 | Show a final ready state | Must | Successful setup ends with an explicit confirmation and next action. |
| FR-09 | Offer privacy-safe diagnostic details | Could | User can copy diagnostics with secrets and tokens redacted. |

## 6. Non-functional requirements

- **Security:** Credentials must use supported secure authentication and must not appear in logs or diagnostic exports.
- **Reliability:** Network timeouts and temporary failures must produce recoverable states.
- **Performance:** URL validation and local folder checks should feel responsive; long-running tasks must show progress.
- **Accessibility:** Controls and status messages should be keyboard accessible and understandable to screen readers.
- **Clarity:** Error messages should explain what happened and one recommended next action.

## 7. Proposed user journey

```mermaid
flowchart TD
    A[Open Code0] --> B[Choose Add Repository]
    B --> C[Paste GitHub URL]
    C --> D{URL valid?}
    D -- No --> E[Show URL guidance]
    E --> C
    D -- Yes --> F[Explain local workspace step]
    F --> G{Local clone exists?}
    G -- Yes --> H[Select existing folder]
    G -- No --> I[Guide user to clone repository]
    I --> H
    H --> J{Folder accessible?}
    J -- No --> K[Show actionable error]
    K --> H
    J -- Yes --> L[Prepare project in Code0]
    L --> M{Preparation successful?}
    M -- No --> N[Show diagnostics and safe retry]
    N --> L
    M -- Yes --> O[Workspace ready]
```

## 8. Wireframe concept

```text
+--------------------------------------------------+
| Add a project to Code0                           |
|                                                  |
| GitHub repository URL                            |
| [ https://github.com/owner/repository         ]  |
|                                                  |
| [ Check repository ]                             |
|                                                  |
| Next step                                        |
| Code0 works with a local project folder.         |
|                                                  |
| ( ) Select an existing local repository          |
| ( ) Show me how to clone this repository         |
|                                                  |
| Repository status                                |
| [ Not checked yet ]                              |
|                                                  |
| [ Continue ]                                     |
|                                                  |
| Help: Repository setup and connection guide      |
+--------------------------------------------------+
```

This is a conceptual wireframe, not a screenshot or representation of the current Code0 UI.

## 9. Error states and recovery

| Scenario | User-facing message direction | Recovery |
|---|---|---|
| Invalid URL | Explain the expected GitHub repository URL format. | Edit URL. |
| Repository inaccessible | Explain that the repository could not be accessed; it may be private or unavailable. | Verify access and authentication. |
| Git unavailable | Explain that Git is required for the clone workflow. | Install/configure Git or select an existing local folder if supported. |
| Folder missing | Explain that the selected path cannot be found. | Select another folder. |
| Network failure | Explain that the connection could not be completed. | Check network and retry. |
| Preparation interrupted | Show the last completed step where possible. | Resume or safely restart. |

## 10. Success metrics

- Repository onboarding completion rate.
- Median time from starting onboarding to workspace-ready state.
- Percentage of users who need to retry.
- Abandonment rate during onboarding.
- Frequency of repeated setup errors.
- User-reported confidence in setup clarity.

Metrics should be instrumented with privacy safeguards and measured against a baseline before claiming improvement.

## 11. Implementation milestones

1. **Discovery:** Map the current workflow and collect failure cases.
2. **UX design:** Prototype URL entry, local folder selection, progress, and error states.
3. **Technical spike:** Validate VS Code workspace APIs, Git availability checks, and secure authentication boundaries.
4. **MVP:** Implement guided onboarding and actionable validation.
5. **Recovery:** Add progress persistence and safe retry/resume where feasible.
6. **Evaluation:** Run usability tests and compare onboarding completion and time-to-ready with baseline.

## 12. Risks and dependencies

- Current Code0 architecture and supported repository onboarding APIs.
- VS Code workspace and filesystem permissions.
- Git availability across supported operating systems.
- GitHub authentication and access permissions.
- Secure handling and redaction of diagnostic data.
- Large repositories and network variability.

## 13. Open questions

- Which repository URL formats are officially supported?
- Does Code0 plan to clone repositories or only attach local workspaces?
- Which setup states can be resumed safely?
- Which connection and indexing statuses are available to the extension?
- What telemetry is permitted and how is user consent handled?

## 14. Definition of done

- A user can follow the guided flow without guessing the next step.
- Invalid URL, inaccessible repository, missing folder, and network failure have distinct messages.
- A user can select an existing local project folder.
- Setup progress and final readiness state are visible.
- Credentials and repository secrets are absent from logs and exported diagnostics.
- Usability testing has been completed with representative developers.

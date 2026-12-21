# Code0 Product Experience Report

## 1. Assessment context

Code0 is an AI-native engineering workspace intended to help developers and AI coding agents understand software projects and codebases. This assessment considers the experience from the perspective of a developer trying to connect a repository, establish a working session, and begin exploring a codebase.

## 2. Developer context

The assessment was approached as a developer working with a GitHub-hosted project and a VS Code-based workflow. The initial goal was to bring a repository into the development environment and use Code0 to assist with understanding and working on the codebase.

## 3. Firsthand friction reported during use

The following points are the developer's own reported experiences and should be treated as qualitative observations:

1. **Repository URL / download friction:** Getting a project from a repository URL into a usable local workspace was difficult and took longer than expected.
2. **Token expiry interruption:** An authentication token expired or became unusable during the workflow, interrupting progress.
3. **Connection instability:** The Code0 connection did not reliably establish or remain available, requiring repeated attempts.
4. **Unclear recovery path:** When the connection failed or authentication stopped working, the next recovery action was not obvious enough to keep the workflow moving.

These observations describe the experience encountered. They do not establish the technical root cause or prove that the same behaviour occurs for all users.

## 4. Why these problems matter

Repository onboarding is often the first interaction a developer has with a code-intelligence tool. If setup, authentication, or connection recovery is difficult, the developer may not reach the product's core code-understanding capabilities. Repeated retries also reduce confidence and create uncertainty about whether the repository has loaded, indexed, or connected successfully.

## 5. Initial product hypotheses

- Make repository onboarding guided and explicit, including the distinction between cloning a repository locally and adding a local workspace to Code0.
- Detect authentication expiry early and offer a clear re-authentication action.
- Show connection state and actionable diagnostics rather than a generic failure state.
- Preserve progress where possible so a retry does not require repeating all previous steps.

## 6. Validation still required

To strengthen this report before submission:

- Record the exact extension version and VS Code version used.
- Capture the exact error text and the step at which the URL/download or connection attempt failed.
- Repeat the repository onboarding flow with a small public repository and a larger repository.
- Record whether token expiry is reproducible and whether re-authentication restores the session.
- Compare the observed workflow with the current official Code0 documentation.

## 7. Conclusion

The main product opportunity is to make the path from a GitHub repository to a working, connected Code0 session more predictable. Improving onboarding, authentication recovery, and connection diagnostics could help developers reach the core product value sooner.

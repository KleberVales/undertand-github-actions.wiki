# 1. Implement best security practices

## 1.1 Use environment protections and approval gates
## 1.2 Identify and use trusted Marketplace actions
## 1.3 Mitigate script injection (sanitize/validate inputs, least privilege permissions, avoid untrusted data at runtime, proper use of quotes in the shell, prefer verified actions over embedded scripts)
## 1.4 Understand the lifecycle of the GITHUB_TOKEN (ephemeral, scoped), configure granular permissions, contrast with the Personal Access Token (PAT), and restrict write scopes.
## 1.5 Eliminate long-lived cloud secrets using the OIDC token (with identification token permission) for federation with cloud providers.
## 1.6 Fix third-party actions in complete commit SHAs; align with immutable actions in hosted runners; Avoid the unjustified use of @main/@v\*
## 1.7 Apply action usage policies (organization/repository whitelists/blocklists, required reviewers for unverified actions)
## 1.8 Generate and verify artifact attestations/provenance (e.g., SLSA, build metadata) and integration during deployment verification.

# 2. Optimize workflow performance and cost

## 2.1 Configure artifact caching and retention for efficiency; apply retention policies programmatically via REST APIs.
## 2.2 Recommend strategies for scaling and optimizing workflows.



# MCP server inventory

## HCS Governance

Used for scope-aware HCS standards, deterministic repository drift checks, and short-lived
provider authentication tokens. No credential material is stored in this repository.

Current limitation: the server does not resolve the local `vault-prospector` checkout or a
repository registry profile, so deterministic drift and automatic ADO work-item mapping are not
available. Standards lookup by repository type still resolves the HCS governance, documentation,
project-management, agents, and AI-workspace rules.



For this checkout, run `./.agents/scripts/Get-RepoPolicyReference.ps1` from the root. Use its credential-free URL for `repo_ref` in the HCS Governance MCP call `bootstrap(repo_or_path=repo_ref, client="<your client>")`, including when an earlier example uses a repo name. Resolve a missing or out-of-scope origin before requesting repository policy.


Use repository-specific guidance when `bootstrap` names the repository and returns `policy.status` of `resolved`. For GitHub and GitLab, match `policy.identity.instance` and `policy.identity.path` to the checkout origin. Use the scope and tracker in that policy, and verify its destination before a tracker write. If the server returns generic guidance or omits the policy, use the checked-in instructions for read-only work and report the unresolved origin.

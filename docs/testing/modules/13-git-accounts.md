# 13 Git accounts (GIT)

Server and browser module. A student connects a GitHub or GitLab account once on the landing page. The token stays in the control plane. Git in the session pod reaches a provider host through the agent (loopback) and the `git-proxy` Deployment, which adds the token. Design: `EduIDE-control-plane` ADR 0023 (`docs/adr/0023-git-accounts-and-git-proxy.md`).

Sources (EduIDE-control-plane, state of branch `git-accounts`, commit `b8f306b`): ADR 0023, `docs/development/git-accounts.md`, `docs/operations/git-proxy.md`, `docs/operations/install.md`, `docs/api/README.md`, chart README of `eduide-control-plane`, `internal/gitapi/gitapi.go` (messages), `internal/gitaccount`, `internal/gitpolicy`, `internal/gitproxy`, `internal/agent/git.go`, `landing-page/src/git.ts`, `landing-page/src/components/GitRepositoryList.tsx`, `GitAccounts.tsx`, `GitApproval.tsx`, `extensions/eduide-session/src/git.ts`, `test/e2e/git_test.go`, `test/e2e/auth_test.go`, `test/e2e/browser/git-accounts.spec.ts`.

## Facts

- The feature is on only when `config.gitAccounts.providers` has at least one entry. Without providers the chart renders no `git-proxy`, no key Secret, no internal service port and no Git NetworkPolicy, and every test in "Feature off" must pass. `GET /api/v1/git/providers` then answers an empty list, every other Git endpoint answers 404 (`not-found`).
- Providers: `{name, type (github|gitlab), host, displayName, clientID, clientSecretRef, caConfigMapRef?, inactivityExpiry (default 2160h)}`. The OAuth redirect URI is exactly `https://<hosts.service>/git/callback`. Provider hosts count as allowed hosts for the launch key `GIT_URI` only.
- Token store: one Secret per user and provider, `git-account-<first 32 hex of sha256(owner, newline, provider)>`, labels `eduide.github.io/component=git-account`, `eduide.github.io/git-provider`, `eduide.github.io/owner-hash`, no `managed-by` label. The value is one AES-256-GCM blob. Only the service reads it. The key is in the Secret `<release>-git-accounts-key` (or `gitAccounts.encryptionKey.secretName`), key name `key`.
- Approvals: one Secret per session, `<session>-git-repos`, owned by the session, label `eduide.github.io/component=git-approvals`, no credential in it.
- The IDE container holds no Git token and no instance token. Its global Git config maps `https://<provider host>/` to `http://127.0.0.1:8082/git/<provider host>/` (`insteadOf`), written by the `eduide-session` extension from `GET /v1/git/hosts`. The agent adds the instance name and token and forwards to the `git-proxy` Service (ports 8080 Git, 9090 metrics and health). The agent serves `/git/` only for a claimed instance (idle warm pod: 403) and only when the operator set `AGENT_GIT_PROXY_URL`, `AGENT_GIT_HOSTS` and `AGENT_GIT_LANDING_URL` (otherwise 404).
- The credential rule: the user's token is used only for the repository the session was started with (`GIT_URI`) and for repositories the user approved for this session. Every other repository of a provider host is read anonymously (public repositories keep working) and never pushed to.
- Repository approval: `gitAccounts.approval.mode` is `off`, `read` or `write` (default `write`), `maxPerSession` default 20. The git-proxy message for a refused repository is "This session may not use <host>/<repo> yet. Approve it here: <link>" (a push: "may not push to"). The link is `https://<hosts.service>/?session=<session>&approveRepo=<url-encoded https URL>&access=<read|write>`; it carries `access=write`, or `access=read` in mode `read`. The page asks for what the mode allows and offers no choice, so an approval grants read and write in mode `write` and read only in mode `read`. "Allow" stays disabled for one second after the page shows or gets the focus. After "Allow" the page says "Approved. You can go back to the IDE and repeat the Git command." and closes its tab when the IDE opened it. With mode `off`, with a push in mode `read`, or without a connected account the old messages stay ("EduIDE uses your <displayName> account only for the repository this session was started with (<repo or none>). Start a session from <host>/<repo> to open it." and "Connect your <displayName> account to open this repository: <landing URL>"). Approving needs the EduIDE bearer token of the session owner, on the landing page, with a click.
- Repository list: with a connected account the home page shows "Your repositories" (tag "Experimental"), `GET /git/providers/{name}/repositories?q=` per connected provider, merged, newest activity first, at most 100 rows, with a search field ("Search repositories"). A list of fewer than 100 entries is filtered in the page, a full one asks the service after 300 ms. GitHub has no name search there: the service filters the 300 most recently pushed repositories. A row opens `/?gitUri=<url>`, so the preflight and the template picker ("Open <repo>") stay the one start path. Without an account the section shows "Connect a Git account to see your repositories here and open them in EduIDE." and one "Connect <name>" button per provider. The route answers `git-not-connected` (409) without an account and `git-provider-error` (502) when the host fails. The token stays in the service, and the call is no use of the account for `inactivityExpiry` (`Manager.TokenWithoutUse`).
- Accounts dialog: connect, state and disconnect are no section of the home page. The profile menu (avatar, top right) has the entry "Git accounts" when `GET /git/providers` lists providers. It opens the dialog "Git accounts" (tag "Experimental") with one row per provider: "Connect", or "Connected as <login>" with "Disconnect" (after a confirmation).
- Approval from the IDE: the git-proxy sends the approval link in the response header `X-EduIDE-Git-Approve`. The agent removes it before git sees the answer and queues one notice of the kind `git-approval` (only for links that start with its landing page URL; `POST /v1/notify` refuses that kind). The terminal message with the link stays. With `eduide-session` 0.3.0 the IDE shows the notice ("Allow this session to read and push to <repo>?", or "... to read <repo>?" for `access=read`) with a button "Approve" that opens the link in a new tab. The agent keeps at most 4 pending approval notices and hands them only to a poll with `approvals=1`, which only 0.3.0 sends. Older images have the terminal link only. The page is deliberately not embedded in the IDE.
- Timing: a connect takes effect within 3 seconds, a disconnect or a removed or lowered approval within 5 seconds (the git-proxy reuses an allowed answer for at most 5 seconds, a denial for 3).
- Connect flow: no cookie. The provider redirects the browser to the landing page route `/git/callback`. The page reads `code` and `state` (or `error` and `state`), removes them from the address bar, logs in, and posts them with its bearer token to `POST /api/v1/git/callback`. The state is sealed (10 minute lifetime), PKCE S256 is used. The callback requires that the state owner equals the bearer owner. Problem codes: `git-invalid-state`, `git-state-expired`, `git-denied`, `git-provider-error`. A state is not single use. Two flows at once both succeed.
- Preflight: `POST /api/v1/git/preflight` `{gitUri}` answers `ok`, `connect`, `no-access`, `not-a-provider` or `unknown`. One `GET info/refs` to the provider with a 3 second timeout, never follows a redirect. Any failure of the request never blocks a launch. A URL with credentials (Artemis) is not sent.
- Template picker: a link with `gitUri` and a missing or unknown `appDef` shows the repository and the listed templates whose `injectableKeys` contain `GIT_URI`. It never forwards `artemisUrl` or an Artemis token.
- Commit identity: for a launch with a `GIT_URI` on a provider host where the user has an account with a stored no-reply address, `GIT_USER` is the display name (login when empty) and `GIT_MAIL` the no-reply address, only for keys the template takes from the token. GitHub Enterprise Server stores no address, so the identity provider values stay. Otherwise the launch data stays as before.
- Limits: connect, callback, disconnect, preflight and approval calls are rate limited per user (the launch rate, own buckets), and so is the repository list. The git-proxy allows 100 requests per second per client IP (burst 400, then 429), 16 requests at the same time per instance (an `ERR` line says so) and cancels a request that moves no byte for 5 minutes (idle deadline, not total time). The authorize call allows 20 per second per instance (burst 100), and the token is checked before the limiter is charged.
- Repository path rule (`gitapi.CanonicalRepo`): 2 to 10 segments of letters, digits and `._~-`; no segment is `.`, `..` or `.git` (a leading dot alone is valid, for example `org/.github`); `.git` only as the suffix of the last segment; no name that still ends in `.git` after one suffix is cut. The upstream path is built from the authorised repository, never from the request path.
- The git-proxy serves `info/refs`, `git-upload-pack` and `git-receive-pack` only. Git LFS paths answer 501 with "Git LFS is not supported through EduIDE.". Everything else is 404. It follows no redirect and talks only to provider hosts over HTTPS.
- Network (NetworkPolicies of the release): `session-to-git-proxy` (session pods to `git-proxy` :8080, a pod selector rule of its own), `git-proxy` (ingress from session pods and the metrics scrape; egress DNS, the service :8083, HTTPS to the internet without private ranges), `service-internal` (the service port 8083 accepts only `git-proxy`). The `git-proxy` pod has no service account token and mounts exactly one Secret, the proxy token `<release>-eduide-control-plane-git-proxy-token` (key `token`, also mounted into the service, both read the file on each call); it has no account key and no token store. The service Role gets `list`, `update`, `patch` on Secrets only with providers.
- The idle warm instances are replaced after a change of the Git settings: the agent env (`AGENT_GIT_PROXY_URL`, `AGENT_GIT_HOSTS`, `AGENT_GIT_LANDING_URL`) is part of the spec hash, but only when there is at least one provider and a proxy URL (`internal/controller/build.go`: `gitEnv`, `specHash`; unit tests `TestSpecHashCoversGitSettings`, `TestSpecHashWithoutGitIsUnchanged`). Providers without a proxy URL change nothing. Without providers the hash equals the formula from before the feature, so an upgrade that changes nothing else replaces no idle instance (GIT-13). Claimed pods are never replaced and keep the hosts they started with.
- Two Keycloak clients (install guide): the landing page client is public with PKCE S256 and has redirect URIs on the service host only. The gateway client is confidential with exact redirect URIs for the instance and webview host. `oidc.gatewayClientID` is never in `oidc.clientIDs`.
- Scorpio (the IDE's Git integration) shows the remote message of a refused Git command with an "Open" button, offers "Retry" after connecting, and a restarted session reuses the workspace from Scorpio 3.5.0 (EduIDE/scorpio PR 239).

Each test has one more field than the README names: **Automated** says whether the control plane e2e suite (`make e2e`, `E2E_RUN=TestGitAccounts`) covers it. `go` names the subtest of `TestGitAccounts` in `test/e2e/git_test.go`, `pw` the Playwright spec `test/e2e/browser/git-accounts.spec.ts`, `unit` that only unit tests cover it, `none` that nothing automated does. The e2e suite runs against a fake provider, a fake IDE and a kind cluster. A run on a real installation should spend its time on what only a real environment shows: real GitHub and GitLab, the real IDE with Scorpio, NetworkPolicy enforcement by the cluster's CNI, the real Keycloak clients and the real landing page host. Tests marked `go` or `pw` are still worth a smoke run (GIT-20, GIT-30, GIT-32) and are otherwise skipped when time is short.

Preconditions for the "real provider" tests: OAuth apps registered for this installation, a test account on each provider with one private repository `ft-private`, one public repository `ft-public`, and a second private repository `ft-other`. The user logs in to the provider in the browser pane; the agent never types a password. Every object a test creates is named `ft-`. The user logs in on the landing page in the browser pane, and the agent never types a password there either.

Precondition for every real-provider test below (from "Connect and disconnect" on): the build passes PLAT-11, that is every image of the installation, the agent of a session pod created after the deploy included, equals the registry digest of its tag. A stale agent runs old Git routing: the results would describe a build that is not the one under test. If PLAT-11 fails, record these tests as `blocked` with the digests, fix the environment (agent pull policy `Always`, or a digest reference), deploy again and repeat PLAT-11 first.

Never print or record a token, a code, the `state`, a cookie, or the decrypted content of a `git-account-` Secret. Evidence is status codes, key names, counts and hashes. Do not record the callback URL or an approval link with a real session name.

## Feature off (regression)

### GIT-01 No providers: nothing changes
Safety: prod-safe
Automated: none (the e2e suite runs the whole suite with the feature off first)
Steps: on an installation without `gitAccounts.providers`: `k get deploy,svc,networkpolicy,pdb -l app.kubernetes.io/component=git-proxy`; `k get secret -l eduide.github.io/component=git-account`; `k get cm $P-config -o json | jq -r '.data["config.yaml"]' | yq -o json | jq 'has("gitAccounts")'`; the service start log line with `git_providers`; `GET /api/v1/status`; anonymous probe: `curl -s -o /dev/null -w '%{http_code}\n' -X POST $LANDING/api/v1/git/preflight` and `curl -s -o /dev/null -w '%{http_code}\n' $LANDING/api/v1/git/providers`; with a user token `GET /api/v1/git/providers` and `POST /api/v1/git/preflight`.
Expect: no `git-proxy` objects, no git-account Secret, no `gitAccounts` key in the config, `git_providers: 0` in the log; `status` has no `gitProviders`; the provider list is an empty array; the anonymous `POST` to the preflight answers 401 (a `GET` answers 405, so it is no probe) and the anonymous `GET` of the provider list 401; with a token the preflight answers 404 `not-found` and the landing page still launches a link with a `GIT_URI`; the profile menu has no "Git accounts" entry and the home page shows no "Your repositories".

### GIT-02 Start link to a public repository still works
Safety: test-only
Automated: none
Steps: open `/?appDef=<standalone template>&gitUri=https://github.com/<public repo>.git` as a logged-in user.
Expect: the session starts and Scorpio clones into the workspace root, exactly as before the feature (module 08 result for the same template is the reference).

### GIT-03 Artemis launch still works
Safety: test-only
Automated: none
Steps: module 12 ART tests.
Expect: unchanged. A `GIT_URI` with the Artemis VCS token as user info does not match the `insteadOf` entry (it only matches URLs that start with `https://<host>/`), so the clone goes straight to the host as before, even when the Artemis host is also a provider.

### GIT-04 Session pod without the feature
Safety: prod-safe
Automated: none
Steps: in a running session pod (IDE container): `git config --global --get-regexp '^url\.'`; `git config --list --show-origin | grep -ci insteadof`; env names of both containers.
Expect: exit code 1 and no output for the first command, 0 for the second, no `AGENT_GIT_*` env name in the agent container.

## Configuration and deployment

### GIT-10 Objects of the feature
Safety: prod-safe
Automated: go `feature is on`
Steps: with one provider configured: `k get deploy,svc,pdb,networkpolicy -l app.kubernetes.io/component=git-proxy`; `k get networkpolicy` (names); `k get secret -l eduide.github.io/component=git-account` (names and count only); `k get secret <key secret>` (existence only, never the data; the name is `<release>-git-accounts-key` unless `gitAccounts.encryptionKey.secretName` overrides it); `k get secret <release>-eduide-control-plane-git-proxy-token` (existence only, unless `gitAccounts.proxyToken.secretName` overrides it); `k get deploy $P-service -o json | jq '[.spec.template.spec.volumes[] | tostring | select(contains("proxy-token"))] | length'`; `k get svc $P-service -o jsonpath='{.spec.ports[*].name}'`; `k get role $P-service -o json | jq '[.rules[] | select(.resources | index("secrets")) | .verbs]'`.
Expect: `git-proxy` Deployment with 2 ready replicas and a PodDisruptionBudget (`maxUnavailable 1`); a ClusterIP Service; no HTTPRoute or Ingress for it; NetworkPolicies `session-to-git-proxy`, `git-proxy` and `service-internal` exist; the key Secret (default or configured name) exists; the service has the internal port (8083); the service Role has `list`, `update` and `patch` on Secrets; the `git-proxy` pod spec has `automountServiceAccountToken: false` and exactly one Secret volume (a projection of the proxy token key `token` only, no account key, no token store); the proxy token Secret exists and the service Deployment mounts it too.

### GIT-11 Proxy is not reachable from outside or from foreign pods
Safety: test-only
Automated: go `foreign pods cannot reach git-proxy or the internal port of the service`
Steps: from outside the cluster request `https://<service host>/git/github.com/` and `https://<service host>/api/v1/git/callback` without a token; from an `ft-` pod without session labels in the namespace, `curl -m 5` the `git-proxy` Service on 8080 and the service's internal port 8083. Needs a CNI that enforces NetworkPolicies.
Expect: outside: the landing page's HTML for the first (a route of the SPA), 401 for the second, never a Git answer. Foreign pod: timeout (exit code 28) on both. A control from a pod that is allowed (a session pod to 8080) shows the path works.

### GIT-12 Invalid provider config is refused
Safety: test-only, disruptive
Automated: unit (config validation)
Steps: `helm template` (dry run, no install, on top of the chart's `ci/test-values.yaml`) with an unknown `type` and a host with a path. On a test install: a duplicate provider name, then a duplicate host.
Then, with providers configured, `helm template` with `--set networkPolicy.enabled=false`, again with `--set networkPolicy.enabled=false --set networkPolicy.allowDisabledWithGit=true`, and with `--set-string networkPolicy.allowDisabledWithGit=false`.
Expect: schema validation fails with a message that names the field, nothing is installed. A duplicate name or host renders, and the service refuses to start with `config: ... is not unique` (the old pods keep serving). With `networkPolicy.enabled=false` the render fails with a message naming NetworkPolicy; with `allowDisabledWithGit=true` it renders (no Git NetworkPolicies); `--set-string networkPolicy.allowDisabledWithGit=false` fails schema validation (a string is not a boolean).

### GIT-13 Idle warm instances follow the Git settings
Safety: test-only, disruptive
Automated: unit (`TestSpecHashCoversGitSettings`, `TestSpecHashWithoutGitIsUnchanged`); the replacement of real pods: none
Needs: a real pool (`<TPL_POOL>`, `minIdle` at least 1), permission to change the environment's Git settings and deploy (README, module 11), a test environment that is announced. Never on production.
Steps:
1. Note the idle instances: `k get pods -l eduide.github.io/pool=<pool>,eduide.github.io/state=idle -o custom-columns=NAME:.metadata.name,HASH:'.metadata.annotations.eduide\.github\.io/spec-hash',CREATED:.metadata.creationTimestamp` and the agent env names of one of them (`k get pod <pod> -o json | jq -r '.spec.containers[] | select(.name=="agent") | .env[].name' | grep -c AGENT_GIT`). Note also one claimed session pod (`state=claimed`), if there is one.
2. Change a Git setting in `environments/$ENV/values.yaml` (`eduide-control-plane.config.gitAccounts`): add a provider, or remove all providers (feature off). Deploy it (module 11 procedure).
3. Poll the same listing every 20 seconds for three minutes.
4. Start a new session on `<TPL_POOL>` (warm) and ask its agent for the hosts: `k port-forward <pod> 38082:8082 >/dev/null 2>&1 & PF=$!; sleep 3; curl -s http://127.0.0.1:38082/v1/git/hosts | jq 'keys'; kill $PF` (the claimed pod answers).
5. Control: a second deploy that changes nothing about Git (the same values again), with providers set. Compare names and hashes of the idle instances before and after.
6. Control for an installation without providers (feature off from the start): a deploy that changes nothing else (UPG-05).
Expect: after step 2 the idle instances get a new `spec-hash` and are replaced one by one (a new pod before an old ready one goes, `idleReady` does not drop, POOL-06); every new idle instance has the agent env `AGENT_GIT_HOSTS` with the new provider hosts (or no `AGENT_GIT_*` env when the feature is off); the session from step 4 reports the new hosts on `GET /v1/git/hosts` (an empty list when off); the claimed pod keeps its old hash, UID and hosts. Step 5: the same pod names and hashes, nothing replaced. Step 6: the same pod names and hashes, nothing replaced (`TestSpecHashWithoutGitIsUnchanged`). An idle instance that keeps its old hash after step 2 would hand out sessions without the Git route: a finding.
Cleanup: restore the previous Git settings and deploy again (the idle instances roll once more); `ft_cleanup`.

## Connect and disconnect

### GIT-20 Connect (real provider)
Safety: test-only
Automated: pw `connect through the page`, go `session with a connected account` (fake provider only)
Steps: profile menu (avatar), "Git accounts", "Connect" on each provider. The user consents at the provider in the browser pane.
Expect: the page returns to where it was, the address bar has no `code` or `state`, the provider row in the dialog shows "Connected as <login>" and the home page lists the repositories; one new `git-account-` Secret with the three labels; the service log has no code, state or token; `GET /git/providers` has no token field.

### GIT-21 Connect resumes a pending launch
Safety: test-only
Automated: pw `a start link to the private repository asks to connect, then launches`
Steps: disconnected, open a start link to `ft-private`.
Expect: the page says "This repository needs your <name> account" (the repository may also not exist), offers "Connect" and no "Start anyway". After the consent the same launch continues without opening the link again, and the repository is cloned in the IDE.

### GIT-22 Callback needs the owner of the flow
Safety: test-only
Automated: go `another user cannot complete my flow`
Steps: start a connect as user A. Take the `code` and `state` from the provider's redirect (do not record them). As user B, post them to `POST /api/v1/git/callback` from the landing page context. Then post them as user A.
Expect: B gets 400 `git-invalid-state`, no Secret is created for either user, the provider is not called for B (service log). A completes the flow (200, the provider and login). There is no cookie anywhere in the flow: `Set-Cookie` does not appear on the callback exchange.

### GIT-23 Callback rejects a tampered, expired or denied state
Safety: test-only
Automated: go `denied at the provider` (denied only); unit (state, expiry)
Steps: post a callback with a changed `state`; with a valid state after its 10 minute lifetime; with `error=access_denied` and a valid state.
Expect: 400 with `git-invalid-state`, `git-state-expired` and `git-denied`. No Secret, no provider call (service log). The page shows a message for each code and returns to the home page.

### GIT-24 Disconnect
Safety: test-only
Automated: go `disconnect`, pw `connect through the page`
Steps: with a running session of `ft-private`, "Disconnect" in the dialog "Git accounts" behind the profile menu (the dialog asks first). Fetch in the session every second.
Expect: the Secret is gone; the provider's settings page no longer lists the EduIDE authorization (user checks in the browser pane); the session's next private fetch fails with the connect message within 5 seconds; a new session fetch fails the same way.

### GIT-25 Revocation at the provider
Safety: test-only
Automated: go `refresh after the access token expired` (refresh only), unit (`invalid_grant`)
Steps: connected, revoke the authorization in the provider's settings, then fetch a private repository in a session (GitLab: after the access token expired, or at once for GitHub).
Expect: the fetch fails with the connect message; the Secret is deleted on that use; the dialog and the home page show "Connect" again. The effect comes within 5 seconds of the next request after a cached answer ends.

### GIT-26 Inactivity expiry
Safety: test-only, disruptive
Automated: unit (sweep)
Steps: set `inactivityExpiry` of one provider to a short value on the test environment, connect, wait, wait for the hourly sweep (it has jitter), restore the value.
Expect: the account is revoked and deleted; an account used within the window stays. The annotation `eduide.github.io/git-last-used` is written at most once per 24 hours.

### GIT-27 Switch account keeps the working account
Safety: test-only
Automated: unit
Steps: connected as account 1. On the gate ("This repository needs your ... account" or "Connect another account"), choose "Switch account" and cancel at the provider; then do it again and finish with account 2 (sign out at the provider first, it remembers its login).
Expect: after the cancel the Secret still holds account 1 and `GET /git/providers` still shows its login. After the finish the account is account 2 and the old token is revoked at the provider (user checks the authorized applications). The page tells the user to sign out at the provider to really switch.

## Repository list and accounts dialog

### GIT-63 Repository list is shown and sorted
Safety: test-only
Automated: go `repository list after connect` (the listing route against the fake provider)
Steps: connected, open the home page. Read "Your repositories" and compare it with the provider's own list of the account (user checks in the browser pane, sorted by last activity). Also `GET /api/v1/git/providers/<name>/repositories` from the landing page context (status and field names only). Connect a second provider and reload.
Expect: the section carries the tag "Experimental"; the rows are the repositories the account can reach, the most recently changed first, each with its full name, "private" for a private one and "active <time>"; `ft-private`, `ft-public` and `ft-other` are among them. At most 100 rows. The route answers 200 with `fullName`, `url`, `private` and `updatedAt` per entry and no token field. With two providers the rows of both are merged and sorted by activity. While loading the page shows "Loading repositories...", and "No repositories found." for an empty account.

### GIT-64 Repository search
Safety: test-only
Automated: none
Steps: type a part of `ft-other` into "Search repositories", in lower and in upper case. Type a string that matches nothing. On GitHub with an account of more than 300 repositories, search for a repository that is not among the 300 most recently pushed ones. Watch the network log while typing.
Expect: the list narrows to the repositories whose full name contains the text, case-insensitive; "No repositories found." for no match. With fewer than 100 repositories the page filters the list itself and makes no new call while typing. With a full list it asks the service with `q=` after about 300 ms. On GitHub the search covers the 300 most recently pushed repositories only, so the older repository is not found (the limit is documented for students).

### GIT-65 A click starts a session with that repository
Safety: test-only
Automated: none
Steps: click the row of `ft-private`. Choose a template in "Open <repo>". Then revoke the account at the provider in a second tab and click the row again in the stale list.
Expect: the address is `/?gitUri=<url>`, the page shows "Open <repo>" with "Choose a template for this repository." and the listed templates whose `injectableKeys` contain `GIT_URI`. The pick starts a session that clones `ft-private` (the preflight runs as for a start link, GIT-80). After the revocation the page shows "This repository needs your <name> account" instead of a failed clone.

### GIT-66 No list without a connected account
Safety: test-only
Automated: go `repository list needs an account` (409 `git-not-connected`)
Steps: disconnected, open the home page. Then `GET /api/v1/git/providers/<name>/repositories` from the landing page context.
Expect: "Your repositories" shows no repositories, only "Connect a Git account to see your repositories here and open them in EduIDE." and a "Connect <name>" button per provider. The route answers 409 with the code `git-not-connected`. "Connect <name>" leads to the provider's consent screen as in GIT-20.

### GIT-67 Accounts dialog is behind the profile menu
Safety: test-only
Automated: none
Steps: look at the home page for a "Git accounts" section. Click the avatar (top right). Choose "Git accounts". Connect, then "Disconnect" and confirm, then close the dialog. Switch the page language to German once.
Expect: the home page has no section with the connect and disconnect buttons of the accounts. The menu has the entry "Git accounts" (German: "Git-Konten"), only when the installation has providers. The dialog "Git accounts" carries the tag "Experimental" and has one row per provider: "Connect", or "Connected as <login>" with "Disconnect". "Disconnect" asks "Disconnect <name>?" first. After the disconnect the row says "Not connected", the Secret is gone (GIT-24) and the home page list is replaced by the connect hint (GIT-66).

### GIT-68 Listing does not extend the inactivity expiry
Safety: test-only, disruptive
Automated: none (unit coverage of `TokenWithoutUse` only)
Steps: connected, no session used the account. Note the annotation `eduide.github.io/git-last-used` of the `git-account-` Secret (the value is a time, not a secret). Open the home page and search a few times so the list is called. Read the annotation again. For the full effect set `inactivityExpiry` of the provider to a short value as in GIT-26, only open the home page (no session, no preflight) until the value would have passed, then wait for the sweep, and restore the value.
Expect: the annotation does not change after listing. The account expires after `inactivityExpiry` although the list was loaded in between. A preflight or a session start still counts as a use (GIT-26).

## Clone, fetch and push in a session

### GIT-30 Private clone by start link
Safety: test-only
Automated: pw `a start link to the private repository asks to connect, then launches`, go `session with a connected account` (fake IDE)
Steps: connected, open a start link to `ft-private`.
Expect: Scorpio clones into the workspace root without any prompt.

### GIT-31 Clone of another private repository in the terminal
Safety: test-only
Automated: go `second private repository is refused with an approval link`
Steps: connected, session of `ft-private`. In the terminal: `git clone https://<host>/<user>/ft-other.git /tmp/o`.
Expect: the clone is refused (the credential is not used for another repository, the anonymous read of a private repository fails). With approval mode `read` or `write`: `remote error: This session may not use <host>/<user>/ft-other yet. Approve it here: <link>`. With mode `off`: `EduIDE uses your <displayName> account only for the repository this session was started with (...)`. Without an account: the connect message. `/tmp/o` does not exist or is empty. One log line in the git-proxy (`anonymous-other`, only if the request failed).

### GIT-32 Push to the session repository
Safety: test-only
Automated: go `clone, commit and push the session repository` (fake IDE)
Steps: in the session of GIT-30 commit a file and `git push`; then commit a second file and push it with the Git view of the IDE.
Expect: both succeed; the commit shows on the provider under the student's account; the `git-proxy` log has one push line (salted user, session, provider, repository, result `ok`) and no token.

### GIT-33 Push to another repository is refused
Safety: test-only
Automated: go `push elsewhere is denied`
Steps: in a public clone of another repository (or an approved one with access `read`) commit and `git push`.
Expect: refused. Mode `write` and a connected account: the message "This session may not push to ... yet. Approve it here: ..." with `access=write`. Mode `read` or `off`: "EduIDE only pushes to the repository ...". The repository on the provider is unchanged. One deny line in the log (`push-rule`).

### GIT-34 Session without a repository cannot use the account
Safety: test-only
Automated: go `push elsewhere is denied` (push only)
Steps: connected, start a session without `gitUri` (a tile). In the terminal clone `ft-private`, clone `ft-public`, and push a commit made in `ft-public`.
Expect: the clone of `ft-private` is refused with the approval message (the session has no repository, so the credential is not used), the clone of `ft-public` works anonymously, the push is refused with the approval or push-rule message.

### GIT-35 Connect inside a running session
Safety: test-only
Automated: go `session without an account` (public only)
Steps: connected, start a session from `ft-private`, then disconnect in the dialog "Git accounts". In the terminal `git fetch` fails with the connect message. Connect again in another tab and repeat `git fetch`.
Expect: the first fetch fails with "Connect your <displayName> account to open this repository: <landing URL>". The second works without a restart, within 3 seconds of the connect.

### GIT-36 Public repositories without an account
Safety: test-only
Automated: go `session without an account`
Steps: disconnected, clone `ft-public` and any public repository of another owner in the terminal.
Expect: works (anonymous pass-through).

### GIT-37 Workspace reattach
Safety: test-only
Automated: none
Steps: session with a saved workspace on `ft-private`, stop it, start it again from the landing page (no link), `git pull` and `git push`.
Expect: both work; `.git/config` still has `https://<host>/...` as the remote URL (never the proxy address). Needs Scorpio 3.5.0 or later for the IDE to reuse the workspace (see GIT-95).

### GIT-38 Commit identity
Safety: test-only
Automated: go `identity` (service side)
Steps: connected on a provider with a no-reply address. Start from a link to `ft-private`: in the IDE terminal `git config user.name` and `git config user.email`. Repeat in an Artemis session, in a session of a public repository without an account, in a session started from a tile, and (if available) with a GitHub Enterprise Server provider.
Expect: provider session with account: the account's display name (login when empty) and the platform's no-reply address (`<id>+<login>@users.noreply.github.com`, `<id>-<login>@users.noreply.<host>`). A GitHub Enterprise Server host, Artemis, a tile, a repository without an account: the name and e-mail of the EduIDE login, as before. The launch data has no control characters in the name.

### GIT-39 Large repository
Safety: test-only
Automated: unit (streaming test with a throttled provider)
Steps: clone a repository of several hundred MB through the proxy; watch `git-proxy` memory (`k top pod`).
Expect: the clone finishes; memory stays below its 64Mi limit and flat (streaming, no buffering); a slow but moving transfer is never cut.

### GIT-40 Token refresh during a long session (GitLab)
Safety: test-only
Automated: go `refresh after the access token expired` (fake provider)
Steps: connected to a GitLab provider, keep a session open past the access token lifetime (2 hours), then fetch and push `ft-private`.
Expect: both work without a new consent. Two parallel fetches right after the expiry both succeed (refresh lock).

## Repository approval

The approvals of these tests need approval mode `write` (the default) unless a test says otherwise. Do not record the link with a real session name; the page may be opened by copying it into the browser pane.

### GIT-70 A refused repository prints an approval link
Safety: test-only
Automated: go `second private repository is refused with an approval link`
Steps: connected, session of `ft-private`. `git clone` of `ft-other`; then in a clone of a public repository `git push`.
Expect: the first message ends in a link `https://<hosts.service>/?session=<session>&approveRepo=<url-encoded https URL of ft-other>&access=write` (approval mode `write`), the push message has `access=write` too. The link holds no token, code or state.

### GIT-71 Approve, then clone
Safety: test-only
Automated: go `approve read, then write`, pw `the approval page approves only after a click`
Steps: open the link of GIT-70 in the browser pane as the session owner. Check the page, click "Allow". Repeat the `git clone` of `ft-other` in the terminal.
Expect: the page says "Approved. You can go back to the IDE and repeat the Git command."; the clone works within 5 seconds. `GET /sessions/<name>/git/repositories` lists the repository with access `write` (see GIT-69). One audit line `git repository approved` in the service log.

### GIT-72 Push after the approval
Safety: test-only
Automated: go `approve read, then write`
Steps: after GIT-71, commit a file in the clone of `ft-other`, `git push`. Open the link again and click "Allow" a second time.
Expect: the push works within 5 seconds without a second approval, the commit shows on the provider, one push line in the git-proxy log. The approval is raised, not duplicated (approving again is idempotent).

### GIT-73 Remove an approval
Safety: test-only
Automated: go `delete the approval`, `repositories of the session`, pw `the approval page approves only after a click`
Steps: "Remove" next to the repository on the approval page (or `DELETE /sessions/<name>/git/repositories`). Fetch in the clone every second.
Expect: the fetch fails with the approval message within 5 seconds. The list is empty. One audit line `git repository approval removed`. The Secret `<session>-git-repos` has no credential (only repository, access and time).

### GIT-74 Approval modes `read` and `off`
Safety: test-only, disruptive
Automated: unit (`mayUseCredential` per mode)
Steps: on a test installation set `gitAccounts.approval.mode: read`, wait for the service rollout. Repeat GIT-70. Set `off`, repeat. Restore the value.
Expect: mode `read`: the clone message has a link (`access=read`), `PUT` with `access: write` answers `git-access-not-allowed`, the push message has no link ("EduIDE only pushes to ..."). Mode `off`: no link at all, `PUT` answers `git-approval-disabled`, stored approvals stop counting at once. Both cases: the session repository works as before.

### GIT-75 Limit per session
Safety: test-only
Automated: unit
Steps: note the current `maxPerSession`, set it to 2 on a test installation and wait for the service rollout. Approve two distinct repositories, then a third (or approve 20 distinct public repositories in a loop with `PUT` from the page context, 20 is the default limit, then one more). Restore the previous value.
Expect: the extra `PUT` answers `git-approval-limit`. Approving an existing repository again still works.

### GIT-76 Another user's session
Safety: test-only
Automated: go `another user and bad requests`
Steps: user B calls `GET`, `PUT` and `DELETE /sessions/<A's session>/git/repositories` from the page context, also for a session that does not exist and one that is being deleted.
Expect: B gets a problem (`not-found`), never the approvals of A. A `PUT` for a host that is not a provider answers `git-not-a-provider`, without an account `git-not-connected`. Nothing is approved.

### GIT-77 The approval page names session and repository and approves nothing without a click
Safety: test-only
Automated: pw `the approval page approves only after a click`
Steps: open the link as the owner. Read the page. Reload it. Close it without a click.
Expect: the page "Allow Git access for a session?" shows the session (title or template, start time), the repository, the "Requested access" as "Read and write (clone, fetch and push)" ("Read (clone and fetch)" in mode `read`) and no choice of access, the sentence that the student should allow only a request just made themselves, and "Allow" and "Decline". Opening the link approved nothing (the list is empty). An approval link never starts a launch.

### GIT-78 Malformed links are refused
Safety: test-only
Automated: pw (`access=root` only), unit (parser)
Steps: open the home route with `approveRepo` values: a path with a percent-encoded character (`%2e%2e`, `%2F` inside a segment), a `.git` segment, 11 segments, a URL with user info, with a port, with a query, `http://`; a session name that is not a DNS label; `access=root`.
Expect: each shows "This link is not valid. Nothing was approved." and makes no call to the service (browser network log). A repository is shown the way the service compares it (lower case host, no `.git`).

### GIT-79 Code in the pod cannot approve
Safety: test-only
Automated: go `pod cannot approve`
Steps: in the IDE container: `curl -m 5 -X PUT` the public route of the service for the session's repositories with no token, and with a made-up bearer; `curl` the git-proxy with the loopback agent path (`http://127.0.0.1:8082/git/<host>/...`) for the refused repository.
Expect: no connection (the egress deny list) or 401, never 2xx. Afterwards the approval list is still empty. The authorize call is not reachable from the pod (GIT-53).

### GIT-69 Approval grants write in mode `write`
Safety: test-only
Automated: go `approve read, then write` (the old two step flow, to be adjusted), pw `the approval page approves only after a click`
Steps: mode `write` (default), session of `ft-private` with a connected account. `git clone` of `ft-other`, open the link, read the page, click "Allow". Then commit in the clone and `git push`. Read `GET /sessions/<name>/git/repositories`.
Expect: the link has `access=write`. The page shows "Requested access: Read and write (clone, fetch and push)" and no choice. After "Allow" the page says "Approved. You can go back to the IDE and repeat the Git command." The clone and the push both work within 5 seconds without a second approval. The list shows the repository with access `write`. A tab that the IDE opened (GIT-94) closes itself after the approval; a tab you opened yourself stays and shows the text.

### GIT-84 Approval grants read in mode `read`
Safety: test-only, disruptive
Automated: unit (`mayUseCredential` per mode)
Steps: set `gitAccounts.approval.mode: read` as in GIT-74 and wait for the service rollout. Repeat the clone of `ft-other`, open the link, click "Allow", clone again, commit and `git push`. Restore the value.
Expect: the link has `access=read`. The page shows "Requested access: Read (clone and fetch)". A link edited to `access=write` shows the same read text, and "Allow" approves read only (the page asks for what the mode allows, whatever the link says). The clone works. The list shows access `read`. The push is refused with the message without a link ("EduIDE only pushes to ...").

### GIT-85 Allow is disabled for one second
Safety: test-only
Automated: none
Steps: open an approval link in the browser pane and read the state of "Allow" right after the page appears (read the accessibility tree twice, one second apart, or click at once). Switch to another tab for 5 seconds and come back. Open the page in a background tab and bring it to the front.
Expect: "Allow" is disabled while the lists load and for one second after the page shows or gets the focus, then it becomes enabled. A click during that time approves nothing (the list stays empty). "Decline" is not delayed.

### GIT-86 At most 4 pending approval notices
Safety: test-only
Automated: unit `TestApprovalNoticesAreBoundedAndNeverEvictOthers`
Steps: IDE image with `eduide-session` 0.3.0, session with approval mode `write`. In the terminal clone 6 distinct repositories that need an approval (for example `ft-other` and five more of the account). Do not approve any. Poll the agent as the extension does: `curl -s -m 5 'http://127.0.0.1:8082/v1/session?approvals=1' | jq '[.notices[] | select(.kind=="git-approval")] | length'` (use the poll route that the extension uses, check the path in the agent API first). Then trigger an idle warning (let the activity monitor warn) and poll again.
Expect: 4 `git-approval` notices at most, one per distinct link (the same repository twice gives one). The IDE shows at most 4 "Approve" notices. The idle or max warning still arrives and is not evicted by the approval notices. Without `approvals=1` the poll holds no `git-approval` notice.

## Preflight and template picker

### GIT-80 Preflight results
Safety: test-only
Automated: go `preflight before connect`, `preflight after connect`, pw `a start link to the private repository asks to connect, then launches`
Steps: from the page context `POST /git/preflight` for `ft-private` disconnected (`connect`), connected (`ok`), `ft-private-does-not-exist` connected (`no-access`), `ft-public` (`ok`), and a non-provider repository (`not-a-provider`, nothing checked).
Expect: the results above. For `no-access` the page names the connected account and offers "Connect another account" or "Back". The service log does not carry the URL or a credential.

### GIT-81 Provider down does not block the launch
Safety: test-only, disruptive
Automated: unit (`preflight` returns undefined on failure)
Steps: add a provider with an unreachable host (a name that does not resolve) on a test installation, open a start link to a repository on it; and a start link while the service answers 404 or 429 for the preflight if one can be provoked.
Expect: the preflight answers `unknown` within about 3 seconds (or fails), and the launch goes ahead with the clone failing later with the provider message. Never a blocked page. Remove the provider again.

### GIT-82 Artemis launch skips the preflight
Safety: test-only
Automated: none
Steps: open an Artemis launch link (module 12) with the browser network log open.
Expect: no call to `/git/preflight` for a URL with credentials; the launch runs as before.

### GIT-83 Template picker for a link without a usable `appDef`
Safety: test-only
Automated: none
Steps: open `/?gitUri=<ft-private URL>` (no `appDef`), `/?appDef=does-not-exist&gitUri=<URL>` and `/?appDef=<name>&gitUri=<URL>&artemisUrl=<URL>`; and `/` plus a made-up `appDef` without `gitUri`.
Expect: the first two show the repository and the listed templates whose `injectableKeys` contain `GIT_URI` (check with `GET /templates`); the pick launches with the repository (after the login, and the preflight). The Artemis token is never forwarded. A link without `gitUri` and without `appDef` does nothing, and no launch starts before the login.

## Limits and errors

### GIT-41 LFS is refused with a clear message
Safety: test-only
Automated: unit
Steps: clone a repository that uses Git LFS.
Expect: the Git objects clone; the LFS download fails with "Git LFS is not supported through EduIDE." (HTTP 501). No credential appears in the pod.

### GIT-42 Platform API is not proxied
Safety: test-only
Automated: unit (path allowlist)
Steps: in the IDE container: `curl -s -m 5 -o /dev/null -w '%{http_code}' http://127.0.0.1:8082/git/<host>/api/v4/user` (GitLab) or `/git/api.github.com/user`.
Expect: 404 (or 403 for `api.github.com`, which is no provider host), never account data.

### GIT-43 Unknown host is not proxied
Safety: test-only
Automated: unit
Steps: `curl -m 5 -i http://127.0.0.1:8082/git/example.org/x.git/info/refs?service=git-upload-pack` in the IDE container.
Expect: refused (403 or 404, not a Git answer). The git-proxy opens no connection to a host that is not a provider (proxy log has no line, or `unknown-host`).

### GIT-44 Proxy outage
Safety: test-only, disruptive
Automated: none
Steps: scale `git-proxy` to 0, try a public and a private clone in a session, scale back.
Expect: both fail with a clear message (agent: 502 `git proxy unavailable`, `git proxy unreachable` in the agent log); sessions, the IDE and Artemis clones keep working; after the scale-up Git works again without a session restart.

### GIT-45 Service internal port unavailable
Safety: test-only, disruptive
Automated: none
Steps: scale the service to 0 (or break the policy `service-internal` on a test installation), `git fetch` in a session, restore.
Expect: "EduIDE cannot check your access right now"; git-proxy metric `unavailable` rises; recovery without a restart of the session.

### GIT-46 A wrong token for another instance does not block my session
Safety: test-only
Automated: unit (limiter, token-first order)
Steps: two sessions, user A and user B, both fetching every second. From the IDE container of B, send 60 `curl -m 5` requests to the `git-proxy` Service with the instance name of A (it is in A's IDE URL) and a made-up bearer. Stay below 100 requests per second.
Expect: all 60 answer 401. A's fetches keep working without a failure or delay. The service log shows no rate limit for A's instance.

### GIT-47 Parallel Git requests of one session are capped
Safety: test-only
Automated: unit
Steps: in one session start 30 parallel `git clone` of a large repository (or `curl` with `--limit-rate` on `info/refs`); in another session fetch at the same time.
Expect: some of the 30 fail with "Too many Git requests of this session run at the same time"; the others complete. The other session is not affected. A 429 from the proxy is not reached by Git commands (100 per second per IP).

### GIT-48 Idle transfer is cut, a slow transfer is not
Safety: test-only
Automated: unit
Steps: `curl --limit-rate 10k` an upload-pack of a mid size repository (must keep moving), and a request that sends headers and then nothing for more than 5 minutes.
Expect: the first finishes; the second is cancelled with "The transfer stalled and EduIDE cancelled it".

### GIT-49 Repository path rules
Safety: test-only
Automated: unit (`CanonicalRepo`)
Steps: in the IDE container `curl --path-as-is -s -m 5 -o /dev/null -w '%{http_code}'` the loopback agent path for `info/refs?service=git-upload-pack` of: `<owner>/ft-private.git` (reference), `<owner>/.git/ft-private.git`, `<owner>/../ft-other.git`, `<owner>/ft-private.git.git`, a path with 11 segments, a path with a space or `%2e`.
Expect: the reference gives a Git answer (the credential is used for the session repository). The others give 404 or a Git `ERR` message and never a response with the credential. The git-proxy log has no `ok` line for them.

## Security

### GIT-50 No token in the pod
Safety: test-only
Automated: go `no token, code or state outside the provider and the service`
Steps: in a session with a connected account, in the IDE container: list env names; `git config --list --show-origin`; `cat ~/.git-credentials` if present; `grep -r` the home directory and `/tmp` for the token prefix patterns (`gho_`, `glpat-`, `oauth2:`, `x-access-token`) and print only a count. Repeat in the agent container's env names (`k get pod -o json | jq`).
Expect: count 0; no credential helper that returns a token; only the `insteadOf` entries. The agent container has `AGENT_GIT_PROXY_URL`, `AGENT_GIT_HOSTS`, `AGENT_GIT_LANDING_URL` (URLs and hosts, no token).

### GIT-51 Instance token is not readable in the IDE container
Safety: test-only
Automated: go `no token, code or state outside the provider and the service`
Steps: `k get pod <pod> -o json | jq '[.spec.containers[] | {name, mounts: [.volumeMounts[].mountPath], env: [.env[]?.name]}]'`; in the IDE container list env names and the file system for the token file named in `AGENT_TOKEN_FILE` of the agent.
Expect: only the `agent` container mounts the token Secret; no env name of `ide` holds a token; the token file path does not exist in `ide`.

### GIT-52 Direct call of the proxy without the agent
Safety: test-only
Automated: go (foreign pods) for the network part; unit for the 401
Steps: from the IDE container `curl -m 5 -i` the `git-proxy` Service on 8080 without headers and with a made-up `X-EduIDE-Instance` and bearer.
Expect: 401, no upstream request (no line in the provider's access, the proxy log has `unauthorized`).

### GIT-53 Service internal port from a session pod
Safety: test-only
Automated: go `foreign pods cannot reach git-proxy or the internal port of the service`
Steps: from the IDE container `curl -m 5` the service's internal port 8083 (`/internal/v1/git/authorize`), with the CNI enforcing policies.
Expect: timeout (exit code 28). If it answers, the proxy token check (403 without it) is the second line of defence: record the missing enforcement as a finding.

### GIT-54 Token store content
Safety: prod-safe
Automated: unit (store), go `no token, code or state outside the provider and the service` (leaks)
Steps: `k get secret -l eduide.github.io/component=git-account -o json | jq '[.items[] | {keys: (.data|keys), labels: .metadata.labels, bytes: (.data|map(length)|add)}]'`.
Expect: one opaque blob per Secret; decoding it does not start with `{` (print only that boolean); labels are exactly the component, the provider name and a user hash, never a login or an e-mail address; no `managed-by` label.

### GIT-55 Nothing secret in logs, CRs and traces
Safety: prod-safe
Automated: go `no token, code or state outside the provider and the service`
Steps: grep the logs of service, `git-proxy`, operator and one agent, the `IDESession` objects, the `<session>-git-repos` Secret keys and the session's launch data key names for token prefixes and for the `state` parameter; print counts only.
Expect: 0 everywhere. The launch data Secret has no Git token key.

### GIT-56 Other user's session cannot use my account
Safety: test-only
Automated: go `session without an account`
Steps: user B's session fetches user A's `ft-private`.
Expect: refused with the connect or no-access message. The proxy picks the account by the session owner only.

### GIT-57 Released session loses access at once
Safety: test-only
Automated: go `idle instance cannot use the proxy`
Steps: note the instance of a session, release the session, replay a fetch through a pod that still runs, and from an idle warm pod `curl -m 5 http://127.0.0.1:8082/git/<host>/<repo>/info/refs?service=git-upload-pack`.
Expect: refused (the authorize answer says `not-ready`; the idle pod answers 403 on `/git/`). An idle warm instance has no access to any account.

### GIT-58 Login cookies are HttpOnly and never reach the IDE
Safety: test-only
Automated: go `TestGatewayAuth` (`login cookies are HttpOnly and never reach the IDE`)
Steps: as a logged-in user open a session in the browser pane. In the page context `document.cookie` (names only). `curl -sI https://instance.<env>/<instance>/` without a login and note the `Set-Cookie` attributes of the flow cookies (`OauthNonce`, `CodeVerifier`). In the IDE terminal `env | cut -d= -f1`.
Expect: `document.cookie` lists none of `eduide-id` (or the configured `oidc.idTokenCookie`), `eduide-authz`, `IdToken`, `AccessToken`, `BearerToken`, `RefreshToken`, `OauthHMAC`, `OauthExpires`; the flow cookies carry `HttpOnly` and `Secure`; the IDE sees no `Authorization` header and no login cookie (the agent strips them; check with the `eduide-session` extension's request log, or record `none` as unverified on a real IDE).

### GIT-59 Two OIDC clients
Safety: prod-safe
Automated: none
Steps: `k get cm $P-config -o json | jq -r '.data["config.yaml"]' | yq -o json | jq '. as $c | {clientIDs: $c.oidc.clientIDs, gateway: $c.oidc.gatewayClientID, overlap: (($c.oidc.clientIDs // []) | index($c.oidc.gatewayClientID) != null)}'`; `k get cm eduide-landing-page -o json | jq -r '.data["config.json"]' | jq '.keycloak'` (client id only); `k get securitypolicy $P-session -o json | jq '.spec.oidc.clientID'`. Ask the realm owner (the agent has no Keycloak admin access) to check the Keycloak settings of the install guide: gateway client confidential, standard flow only, exact redirect URIs for the instance and webview callback with no wildcard; landing page client public with PKCE `S256` required and redirect URIs on the service host only; no direct access grants, implicit flow or service accounts; web origins limited to each client's own hosts.
Expect: `overlap` is `false`, the gateway client id differs from the landing page client id and from every entry of `clientIDs`, the SecurityPolicy names the gateway client. Record each Keycloak setting as confirmed by the realm owner or `blocked`. This is a configuration check only (the agent cannot test the Keycloak side). Its weight depends on the installation:
- Feature off (no providers): an overlap is a recorded finding, not a blocker. Test2 uses one client (`eduide`) for the gateway and the API (run of 2026-11-25), so the test reports a finding there.
- Before repository approval or Git accounts are enabled on a production installation: an overlap is a failing precondition. With one client, script in the IDE origin can obtain an API token that approves repositories and uses accounts. Split the clients first; the install guide of the control plane describes both (`docs/operations/install.md` in EduIDE/EduIDE-control-plane PR 33): create a confidential gateway client, set `oidc.gatewayClientID` to it, keep it out of `oidc.clientIDs`.

### GIT-62 Proxy token rotation without a restart
Safety: test-only, disruptive
Automated: none
Needs: a test install with a provider and a connected account, `kubectl patch` rights on Secrets in the release namespace, an announced test environment. Never on production.
Steps:
1. Note the proxy token Secret `<release>-eduide-control-plane-git-proxy-token` (name only, never print the value) and the pod names of `git-proxy` and the service. Start a baseline `git ls-remote` of `ft-private` in a session (works).
2. Give the Secret a new value: `k patch secret <release>-eduide-control-plane-git-proxy-token --type merge -p '{"stringData":{"token":"<new random value>"}}'` (generate the value locally, do not record it).
3. Every 15 seconds for 3 minutes: an uncached Git request in the session (`git ls-remote` of `ft-private` at least 6 seconds after the previous one, so the decision cache cannot answer), and `eduide_gitproxy_requests_total` by `result` (git-proxy metrics port 9090). Read the git-proxy and service logs of the window.
4. Check the pod names and `restartCount` of both deployments.
Expect: the Git requests work again without a pod restart once both pods have the new file (kubelet sync, about 1 to 2 minutes). While the two pods disagree, uncached requests fail ("EduIDE cannot check your access right now"), the git-proxy counts them as `unavailable` (log `authorize call: status 403`), never as `denied`, and the service log has no rate-limit lines. Pod names and restart counts are unchanged.
Cleanup: set the Secret back to a known value if the install needs the old one, or leave the new one on the test install.

## Browser extension

### GIT-60 Provider hosts from the installation
Safety: prod-safe
Automated: none
Steps: load the extension, set the EduIDE host, open the options page.
Expect: it lists the providers of `GET /api/v1/status` (`gitProviders`) with the refresh time.

### GIT-61 One click from a provider page
Safety: test-only
Automated: none
Steps: on `ft-private` on each provider host, click the toolbar button. Once disconnected, once connected.
Expect: disconnected: the landing page asks to connect, then starts the session and clones. Connected: the session starts and clones without another step.

## Scorpio in a real IDE

These tests need an IDE image with Scorpio 3.5.0 or later and the `eduide-session` extension that writes the `insteadOf` entries (GIT-94 needs `eduide-session` 0.3.0, GIT-95 an older one) (check `status.image.version` of the template and the extension version in the IDE). The e2e suite uses a fake IDE and covers none of them. If the IDE is older, record `blocked` with the version.

Where the plugins are: `/home/theia/plugins/<id>/extension/package.json` (not `/home/theia/plugins/<id>/package.json`). Read name and version with `k exec <pod> -c ide -- sh -c 'for f in /home/theia/plugins/*/extension/package.json; do echo "$f"; grep -m2 -E "^  \"(name|version)\"" "$f"; done'`. The Scorpio folder is `scorpio` and its package name is `artemis-scorpio`; the session extension is `eduide-session`. Expected on the IDE images `pr-251` (run of 2026-11-25): `eduide-session` 0.2.0, `artemis-scorpio` 3.5.0-rc.1. Record the versions found.

### GIT-90 Insteadof entries come from the extension
Safety: test-only
Automated: go (fake IDE does the same), none for the real extension
Steps: start a session on a provider installation. In the IDE terminal: `git config --global --get-regexp '^url\.'`, and (with the session claimed) `curl -s -m 5 http://127.0.0.1:8082/v1/git/hosts | jq 'keys'`.
Expect: one `insteadOf` entry per configured provider host (`url.http://127.0.0.1:8082/git/<host>/.insteadof https://<host>/`); the host list names the provider hosts and the landing page URL; no token.

### GIT-91 Scorpio shows the remote message with an "Open" button
Safety: test-only
Automated: none
Steps: disconnected, open a start link to `ft-private` with the preflight bypassed (start from a tile and use the Git view to clone the URL), or revoke the account in a running session and fetch in the Git view.
Expect: the refusal message of the provider ("Connect your ... account ...: <landing URL>" or the approval message) is shown in the IDE as a message, and the URL has an "Open" button that opens the landing page (or the approval link). No generic "authentication failed" prompt, no credential dialog.

### GIT-92 "Retry" works after connecting
Safety: test-only
Automated: none
Steps: continue GIT-91: connect (or approve) in another tab, then click "Retry" in the IDE message.
Expect: the clone or fetch succeeds without a restart of the session, within 5 seconds of the connect or approval.

### GIT-93 A restarted session reuses the workspace
Safety: test-only
Automated: none
Steps: session with a persistent workspace from `ft-private`, commit locally, stop the session (release), start it again from the landing page without a link.
Expect: the IDE opens the existing workspace (no second clone, no clone error, local commit still there), `git pull` and `git push` work, `.git/config` shows `https://<host>/...`.

### GIT-94 The IDE shows a notice with an "Approve" button
Safety: test-only
Automated: none
Steps: IDE image with `eduide-session` 0.3.0 (check the version as above), approval mode `write`, session of `ft-private`. In the IDE terminal `git clone` of `ft-other`. Click "Approve" in the IDE notice. Click "Allow" on the page that opens. Go back to the IDE and repeat the clone.
Expect: the terminal prints the message with the link as before. The IDE also shows a notice "Allow this session to read and push to <repo>?" with the button "Approve". The button opens the approval page in a new browser tab, not inside the IDE. After "Allow" the tab closes itself, and the repeated clone works within 5 seconds. The approval page is never embedded in the IDE.

### GIT-95 No notice with an older IDE image
Safety: test-only
Automated: unit `TestApprovalNoticesOnlyForCallersThatAskForThem`
Steps: IDE image with `eduide-session` 0.2.0 (for example the image of an older template), approval mode `write`, session of `ft-private`. `git clone` of `ft-other`. Poll the agent without `approvals=1`.
Expect: the terminal message with the link appears and works as in GIT-70. The IDE shows no notice and no idle warning because of the approval. The poll holds no `git-approval` notice.

## Exploration

- Branches and tags as `gitRef` once the templates accept `GIT_REF`.
- Submodules that point to another provider host or to a non-provider host (the submodule is read anonymously unless approved).
- A repository renamed or transferred at the provider while a workspace exists (the rule compares against the old URL).
- Two sessions of the same user pushing at the same time.
- Shallow clone, partial clone, `git fetch --unshallow` through the proxy.
- HTTP/2 between proxy and provider, very slow clients, aborted pushes.
- A rotated client secret: restart of the service needed (`kubectl rollout restart`), the connect fails with `git-provider-error` until then.
- A changed encryption key: stored accounts are treated as not connected and deleted on the next use.
- A provider removed from the config: its Secrets stay (the sweep skips them), the tokens stay valid at the host.
- Two providers connected at once in two tabs.

## Unverified, check in the first run

- The exact problem code and status for a foreign session in GIT-76 (`not-found` is listed for the approval endpoints; the e2e subtest `another user and bad requests` checks it, the source was read only for its name).
- Whether the chart rolls the service by itself after a change of `gitAccounts.approval.mode` (GIT-74).
- What the agent answers for an unknown host (GIT-43): the ADR says only provider hosts, the exact status is not stated.
- What Scorpio does with the credentials in an Artemis `GIT_URI` in a real IDE (ADR: not verified).
- The Scorpio behaviour of GIT-91 to GIT-93 (message with "Open", "Retry", workspace reuse): taken from the brief for Scorpio 3.5.0 and EduIDE/scorpio PR 239, not from the control plane sources.
- The rate of the per-user limits (it is the launch rate, `rateLimit.launchesPerMinute`).
- Whether the real extension strips the login cookies as GIT-58 expects in a real IDE (the e2e test checks the fake IDE).

## Confirmed on test2 (2026-12-02, control plane `sha-869b977`, IDE images `pr-251-26c966a`)

- GIT-86: the poll route is `GET /v1/session?approvals=1`; six distinct repositories give 4 `git-approval` notices, and a repository that does not exist gives the approval message as a private one does. Without `approvals=1` the poll holds none.
- GIT-94: the IDE shows "Allow this session to read and push to <repository URL>?" with the button "Approve"; the button opens the approval page in a new tab, and the tab closes itself after "Allow".
- GIT-95: with `eduide-session` 0.2.0 the IDE shows no notice; the terminal link works.
- GIT-84: the link has `access=read`, a link edited to `access=write` shows "Read (clone and fetch)" and approves read only, the push is refused without a link.
- GIT-68: the annotation is written at most once in 24 hours, so a before and after comparison on the same day proves nothing. Use the short `inactivityExpiry` variant of the steps.
- Restoring `gitAccounts.approval.mode` (GIT-74, GIT-84): `helm upgrade --reuse-values --set ...approval=null` does not bring the default back, the rendered config keeps `mode: read`. Roll back to the revision from before the test (`helm rollback <release> <revision>`) or set the mode explicitly, then check the rendered ConfigMap.

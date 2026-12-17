# Wayfinder: security note for client security teams

**What it is.** A small helper our engineers run on their laptop to reach
your AWS, Azure and Google Cloud resources over private paths. It is one
readable JavaScript file (`wayfinder.cjs`, no dependencies, no build step)
run by Node.js. It starts your clouds' own command-line tools; it has no
server, no agent and no service of its own.

**How it connects.** Only through the cloud providers' managed access paths,
with your identity provider:

| Cloud | Sign-in | Servers | Databases | Kubernetes |
|---|---|---|---|---|
| AWS | IAM Identity Center (SSO), or short-lived STS credentials | SSM Session Manager | Private endpoint, or SSM port forward; IAM auth token or Secrets Manager | EKS private endpoint, or SSM port forward |
| Azure | Entra ID (`az login`) | Azure Bastion native client, Entra ID SSH sign-in, or RDP | Private endpoint; Entra ID token or the user's own password | AKS (private cluster), kubelogin |
| Google Cloud | Google sign-in (`gcloud auth login`) | Identity-Aware Proxy TCP forwarding | Cloud SQL private IP; IAM auth token or own password | GKE private endpoint |

No inbound ports, public IPs, SSH keys or VPNs are needed on your side.

**What it never does**
- Store long-lived keys: AWS access keys starting with `AKIA` are refused;
  only temporary STS credentials are accepted.
- Write database passwords or tokens to disk: they go to the clipboard
  unless the engineer asks to print them.
- Send data anywhere except your clouds' own APIs, and, for a copy
  installed with `git clone`, the Git repository it was cloned from (see
  Updates below). No telemetry and no third-party services.
- Change the engineer's own cloud settings (`~/.aws`, `~/.azure`,
  `~/.config/gcloud`, `~/.kube/config`). The one exception is the AWS
  CLI's caches: `aws sso login` keeps each client's SSO token in
  `~/.aws/sso/cache` (under the client's own SSO session name), and sign out
  deletes that client's token and the role credentials cached from it there,
  and nothing else.

**What it stores** (in `.wayfinder` in the engineer's user folder. On macOS
and Linux its files are created readable only by the engineer. Windows has
no such file modes, so there the folder has the access of the user folder it
sits in, which by default only the engineer and administrators can read):
- Client profiles: account IDs, resource names and endpoints. No secrets.
- A separate sign-in folder per client, so one client's session can never
  be used for another, and credentials from the engineer's shell are
  removed before any command runs.
- A kubeconfig per cluster that fetches short-lived tokens when used.
- `audit.log`: one line per connection (time, user, account, resource,
  action, reason) and per sign out (time, user, client, what was signed
  out).

**Controls**
- Accounts marked `prod` need a reason or ticket for every connection, and
  it is recorded in the audit log. There is no flag to skip it: the UI hands
  the reason to the terminal it opens in a one-time ticket (valid 5 minutes,
  for that account, resource and action only). On AWS the reason is also
  sent with the SSM session (`start-session --reason`), so CloudTrail
  records it. Your cloud's own logs (CloudTrail, Azure Activity Log and
  Bastion logs, Cloud Audit Logs) record every session.
- Sign out per client (**Sign out** in the UI, or `logout <client>`) ends
  the client's open sessions, then ends its sign-ins: AWS SSO through `aws
  sso logout` scoped to that client's session alone, `az account clear` and
  `gcloud auth revoke --all` in the client's own folders, and deletes its
  pasted AWS keys and Oracle Cloud session token and key. Pasted AWS keys
  and Oracle Cloud sessions can't be ended early at the cloud; once deleted
  they can't be used from the laptop. Without sign out, a sign-in lasts until
  it expires: AWS SSO for the session length the client set, Oracle Cloud up
  to 12 hours, Azure and Google until someone signs out. Each sign out is
  recorded in the audit log.
- Client files are checked before use: values with line breaks or other
  control characters are refused, so a profile can't add settings to the
  AWS configuration Wayfinder writes.
- Access is whatever your IAM grants the engineer's identity. Wayfinder
  adds no permissions and works with read-only roles plus the session
  permissions below.
- The optional local web UI listens only on `127.0.0.1`, needs a random
  per-launch token, and rejects other hosts and cross-site requests. The
  token is swapped for an HttpOnly, SameSite=Strict browser-session cookie
  whose key is kept in `<home>/state/ui-session.key` (owner-only), so an
  open tab survives a UI restart; `ui --new-session` rotates it.

**Permissions to grant** (least privilege)
- AWS: `ssm:StartSession` on the instances and port-forward documents,
  `ssm:DescribeInstanceInformation`, `eks:DescribeCluster`, `rds-db:connect`
  for IAM auth, `secretsmanager:GetSecretValue` only if secrets are used.
  Optional: `ec2:DescribeInstances` lets the UI's SSM flags show stopped
  instances (without it they show the SSM agent status only).
  Optional: `eks:ListClusters` for Discover (account and cluster name field).
- Azure: Reader on the Bastion and VMs, Virtual Machine User Login (or
  Administrator Login), Azure Kubernetes Service Cluster User Role.
- Google Cloud: IAP-secured Tunnel User, Compute Viewer (plus OS Login roles
  if used), Kubernetes Engine Cluster Viewer, Cloud SQL Instance User.

**Network egress from the laptop** (directly or through your proxy)
- AWS: VPC interface endpoints for `sts`, `ssm`, `ssmmessages`,
  `ec2messages` and `eks`, plus your SSO portal and `oidc` and
  `portal.sso` in your SSO region.
- Azure: `login.microsoftonline.com`, `management.azure.com`, and your
  Bastion's host (`*.bastion.azure.com`).
- Google Cloud: `accounts.google.com`, `oauth2.googleapis.com`,
  `compute.googleapis.com`, `tunnel.cloudproxy.app`, and
  `container.googleapis.com` and `sqladmin.googleapis.com` if used. Your VMs'
  firewall must allow `35.235.240.0/20` (IAP) on port 22 or 3389.
- Private resources (database and cluster endpoints) over your private
  network, if not tunnelled.

**Updates.** A copy installed with `git clone` checks its Git repository
(usually GitHub) a few seconds after the UI starts and every 6 hours, with
`git fetch`. On the Stable channel (the default) it installs only a
release tag signed with an SSH key listed in `release-signers` in the copy
already installed, never the latest unreleased commits, and only when the
engineer presses Update. The Beta channel (`settings update-channel beta`)
installs the latest commits on main with no signature check, so it trusts
anyone who can push to main; it is meant for the maintainers' own test
laptops. Set `WAYFINDER_UPDATE_CHANNEL=stable` to keep a laptop on signed
releases whatever its settings say. Set `WAYFINDER_UPDATES=off` (or
`settings updates off`) and it makes no checks at all on either channel; a
copy from the release zip never checks.

**Verifying the file.** Each release publishes `SHA256SUMS.txt`.
`node wayfinder.cjs version` prints the running file's SHA-256 so it can be
compared at any time. The source is plain text and can be reviewed in full.

**Revoking access.** Remove the engineer's permissions in your identity
provider; sessions end when their short-lived credentials expire (typically
1 to 12 hours, set by you). Deleting the `.wayfinder` folder removes every
local trace.

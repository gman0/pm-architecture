---
title: Remote provider connections
---

# RFC 016: Remote provider connections

| Status  | Proposed   |
|---------|------------|
| Author  | gman0      |
| Created | 2026-11-19 |
| Updated | 2026-12-01 |

## Summary

This RFC defines APIs and a flow for connecting a remote provider to a PM instance: delivering a kcp ServiceAccount kubeconfig to the provider's external runtime cluster, over a single PM-initiated handshake.

It covers the network scenario where both sides - PM and the remote provider's cluster - can reach each other on HTTPS: PM dials the remote-side `/connect` endpoint, delivers credentials, and PM's kcp is directly reachable from the remote cluster (front-proxy, VWs).

## Motivation

As a service provider today, in order to integrate your service with Platform Mesh, you have to:

1. retrieve the kubeconfig from *your* provider workspace,
2. move it to *your* runtime cluster as a Secret,
3. deploy *your* service operator such that it points to that kubeconfig,
4. keep the SA token up to date.

If you are the same person as the one who *owns* service cluster, then this is feasible. But for third party providers who don't care WHICH specific PM instance wants their services (because there can be many), this is too big of a gap to overcome.

This RFC is scoped to the service provider persona. The other personas could reuse the same mechanism later, but the APIs defined here are provider APIs.

**Goals:**

- Programmatic kubeconfig delivery to a remote provider's cluster, PM-initiated, no manual Secret transport.
- The remote provider doesn't need to know about which and how many PM instances there are.
- As a consequence, support third-party Providers serving many PM instances.

**Non-goals:**

- Introduce dependencies on identity providers of either side.

## Architecture

The architecture defines credentials delivery flow, where PM-side *pushes* kubeconfig material to the provider-side.

In order to achieve that, we need:

- API that makes it possible for the provider to identify a particular PM tenant.
- A well-known HTTPS endpoint where PM can reach the provider, and deliver the kubeconfig.
- API that makes it possible for a user on PM-side to initiate this delivery.
- Protocol of the handshake and the delivery itself.

When PM-side wishes to initiate the delivery, the provider-side needs to verify that this is, in fact, a legitimate tenant that wishes to push its kubeconfig; i.e. the PM-side needs to authenticate with provider-side. This is driven by **registration token** that's linked to a particular tenant.

Then, the two sides trust each other because:

- the provider-side knows that the request is coming from a legitimate tenant because the request it receives authenticates with a signature derived from the registration token;
- the PM-side trusts the provider-side because of TLS.

### APIs

The APIs described in the sections below go through the following flow:

**1. Tenant registration**

The user registers with the remote side, which creates a Tenant on their behalf and returns a registration token.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Remote as remote-side

    User->>Remote: register
    Remote->>Remote: create Tenant<br/>on user's behalf
    Remote-->>User: registration token
```

**2. Service onboarding**

The user creates a `Connection` on the PM side with the registration token. The PM side then uses that token to hand over a kubeconfig to the remote side.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant PM as PM-side
    participant Remote as remote-side

    User->>PM: create Connection (registration token)
    Note right of PM: user grants PM-side the right<br/>to hand over a kubeconfig<br/>under their tenant

    PM->>Remote: POST /v1alpha1/connect over TLS<br/>signed with registration token, carries kubeconfig
    Note right of Remote: remote-side authenticates PM<br/>via token signature —<br/>PM-side trusts remote via TLS
    Remote->>Remote: store kubeconfig<br/>create TenantConnection
    Remote-->>PM: 200 OK
```

**3. Steady state**

The service operator on the remote side uses the kubeconfig to reconcile against the user's PM workspace. Before the SA token expires, it is refreshed with a `TokenRequest`.

```mermaid
sequenceDiagram
    autonumber
    participant PM as PM-side
    participant Remote as remote-side

    loop reconcile
        Remote->>PM: service operator watches / reconciles<br/>resources using the kubeconfig
        PM-->>Remote: resource state
    end

    loop before SA token expiry
        Remote->>PM: TokenRequest (authenticated with current SA token)
        PM-->>Remote: fresh SA token
        Remote->>Remote: rewrite kubeconfig Secret
    end
```
- APIExport `providers.platform-mesh.io` exports `connections.providers.platform-mesh.io` resource. Lives in `root:platform-mesh-system`. Nothing binds it by default at the moment.
- The rest of the APIs, `Tenant` and `TenantConnection`, are CRDs in the `remote.providers.platform-mesh.io` group, living on the remote-side.

The remote-side components are collectively called the **remote providers agent**. They run on the provider's cluster, never in PM.

> On **API STABILITY:** The KRM and REST APIs listed in this document are only for illustrative and proof-of-concept purposes. We will iterate on their exact shape separately.

#### `Tenant` (remote-side)

Tenant represents a tenant of the remote provider (although a customer may have more than one). The remote-side owns it and may create it on the user's behalf. It carries the registration token that PM-side authenticates with during the handshake.

**Example:** a public service provider has a portal where its customers may create an account, fill in their contact and payment information. Any kubeconfig handed over is booked under this tenant. Consumers of the service that will appear on that PM instance (where this kubeconfig originates from) will be charged to this customer.

**Deliverable:** `remote-providers-agent-crds` Helm chart that has the `remote.providers.platform-mesh.io` CRDs. The provider deploys it.

**Deliverable:** `remote-providers-agent-operator` Helm chart for the remote providers agent operator. The provider deploys it.

**Deliverable:** `remote-providers-agent-server` Helm chart for the HTTP server of the remote providers agent. It registers endpoints to handle the communication initiated from the PM-side. This is how the kubeconfig gets from PM to the remote cluster. The provider deploys it, and makes it accessible.

```go
// TenantSpec defines the desired state of a Tenant.
type TenantSpec struct{}

// TenantStatus defines the observed state of a Tenant.
type TenantStatus struct {
	// tokenID is the public portion of the registration token minted for
	// this tenant. The full token lives in a Secret.
	// +optional
	TokenID string `json:"tokenID,omitempty"`

	// ...
}
```

For the MVP, it's enough to leave the spec empty. See [Follow-ups](#follow-ups) for admission/throttling features to add here.

Note the `TokenID` field. We've mentioned the **registration token,** and the `TokenID` refers to that. The token itself is stored separately as a Secret, and is used in Connections to initiate the handshake.

#### `Connection` (PM-side)

Connection links a ServiceAccount in a kcp workspace to a Tenant on the remote-side. To establish that link, it needs the **registration token** and the **URL** of the remote providers agent server. Creating such a Connection then triggers kubeconfig transfer of the associated ServiceAccount token to that remote cluster.

**Example:** the service provider created a Tenant for us and generated a registration token. The provider also runs `remote-providers-agent-server` and exposes it on a public URL. Now, if we want to onboard / "invite" the provider to our workspace, we use that token and URL to create a Connection for some ServiceAccount, so that the provider can bootstrap itself and publish its services on this PM instance.

**Deliverable:** Connection reconciliation is added to the existing `provider-operator`. It reconciles Connections, and dials the remote providers agent server on the remote-side. The PM deploys this automatically.

```go
type ConnectionSpec struct {
	// serviceAccountRef references the ServiceAccount, in the same namespace as this
	// Connection. The JWT token for this ServiceAccount is delivered to
	// the remote-side cluster in the /connect request body.
	// +required
	ServiceAccountRef corev1.LocalObjectReference `json:"serviceAccountRef"`

	// url is the base URL of the remote providers agent server. The
	// versioned /connect path is appended to it.
	// +required
	URL string `json:"url"`

	// registrationTokenSecretRef references a Secret in the same namespace
	// as the Connection containing the registration token string.
	// +required
	RegistrationTokenSecretRef RegistrationTokenSecretRef `json:"registrationTokenSecretRef"`

	// caBundle is an optional PEM-encoded CA bundle used to verify the
	// remote providers agent server's TLS certificate. When empty, system
	// CAs are used.
	// +optional
	CABundle string `json:"caBundle,omitempty"`
}
```

In this RFC, Connection fills only the role of the initial handshake and kubeconfig delivery. Once the remote-side receives the credentials, the Connection is technically not used anymore. See tunneling in [Follow-ups](#follow-ups) for when persistence of the Connection would become important.

Here, the registration token is used only for the initial handshake. Afterwards, even if the token is rotated, the Connection still holds and the kubeconfig on the remote-side stays valid.

#### `TenantConnection` (remote-side)

TenantConnection marks an ongoing connection from some PM instance to this remote cluster. This is created by `remote-providers-agent-server` after a successful handshake. The kubeconfig is then stored in a dedicated Secret `<TenantConnection.Name>-kubeconfig`, and kept refreshed by `remote-providers-agent-operator`.

**Example:** The user has connected to this service provider. Now that it received the kubeconfig, it can bootstrap itself (e.g. create its APIExports, APIResourceSchemas, ContentConfigurations, ...), and start reconciling. If the provider is able to watch many such kubeconfig Secrets, it can serve many PM instances.

```go
type TenantConnectionSpec struct {
	// tenantRef references the Tenant, in the same namespace, that
	// admitted the /connect handshake that produced this TenantConnection.
	// +required
	TenantRef corev1.LocalObjectReference `json:"tenantRef"`

	// kubeconfigSecretRef references the Secret, in the same namespace,
	// holding the delivered kubeconfig. The remote providers agent writes
	// and maintains this Secret.
	// +optional
	KubeconfigSecretRef *corev1.LocalObjectReference `json:"kubeconfigSecretRef,omitempty"`
}

type TenantConnectionStatus struct {
	// phase summarises the delivered kubeconfig's lifecycle: Active or
	// Revoked.
	// +optional
	Phase string `json:"phase,omitempty"`

	// lastRefreshed is the time of the most recent successful SA-token
	// renewal against kcp. The remote providers agent's renewal loop
	// updates this after each TokenRequest; consumers treat a
	// TenantConnection whose lastRefreshed is far behind the SA-token TTL
	// as stale.
	// +optional
	LastRefreshed *metav1.Time `json:"lastRefreshed,omitempty"`

	// ...
}
```

### Registration token format

```
pmrt1.<tokenID>.<secret>
```

- `pmrt1` is the format prefix: **P**latform **M**esh **r**egistration **t**oken, version 1. It makes the token recognizable to secret scanners and log redaction.
- `tokenID` is an identifier. Not secret.
- `secret` is the HMAC credential. `provider-operator` derives a short-lived call credential from it for each `/connect` dial.

The registration token itself never goes on the wire; PM-side only transmits HMAC-signed JWTs derived from it. Treat the token as a sensitive secret.

### Protocol versioning

The handshake endpoint is versioned at the URL path: `/v1alpha1/connect` for the baseline, `/v1alpha2/connect` for a future shape, and so on. `remote-providers-agent-server` mounts one handler per supported version.

Version discovery is explicit. `remote-providers-agent-server` serves an unauthenticated `GET /versions` endpoint that returns the set of handshake versions it accepts, newest first:

```json
{ "versions": ["v1alpha2", "v1alpha1"] }
```

`provider-operator` probes `/versions` on first dial to each remote providers agent server it hasn't seen before, picks the highest version both sides support, and caches the result keyed by the base URL. Subsequent dials skip the probe. If a later dial fails (e.g., the server was upgraded past the cached version), the cache entry is invalidated and the next retry re-probes.

If the two sides don't have any common versions, the Connection signals this using the `KubeconfigDelivered=False` condition with reason `UnsupportedProtocolVersion`.

### Per-call authentication

Each `POST /connect` dial carries an authentication credential in the `Authorization` header. The credential is a short-lived JWT, signed with the registration token's HMAC secret, that binds authentication to this specific request body.

**Wire shape:**

```
Authorization: Bearer <jwt>
```

JWT header:
- `alg` — `HS256`.

JWT body:
- `sub` — `tokenID` (from the registration token). Identifies which `Tenant` this dial is for.
- `iat`, `exp` — standard. `exp - iat` is short; default **60 s**.
- `jti` — random 128-bit, unique per issuance. Enables replay tracking on the remote-side.
- `body_sha256` — base64url-encoded SHA-256 of the raw request body. Binds the credential to this exact payload.

**PM-side (signer):**

1. Compute `sha256(body)` of the serialized `/connect` request body.
2. Build the claims above using `tokenID` from the stored registration token.
3. Sign with `HS256` using the registration token's HMAC secret.
4. Send on `Authorization: Bearer <jwt>`.

**Remote-side (verifier):**

1. Parse the JWT without verifying the signature yet; extract `sub`.
2. Look up `Tenant` by `status.tokenID = sub`. Unknown → `403 UnknownTenant`.
3. Verify signature using the stored HMAC secret and standard JWT claim checks (`exp`, `iat`, `alg == HS256`). On failure, responds with `403 InvalidCredential`.
4. Recompute `sha256(body)` from the incoming request body. Compare to `body_sha256`. On mismatch, responds with `403 BodyMismatch`.
5. Check `jti` against a short-lived replay cache keyed by `(tokenID, jti)`, TTL ≥ `exp - iat` plus clock-skew margin. If the tuple is already in the replay cache, responds with `403 Replay`. Otherwise records it into the cache.
6. Admit the handshake and create the `TenantConnection` + kubeconfig Secret. Respond with `200 OK`.

**Why this shape:**

- `body_sha256` prevents a captured credential from being replayed against a different payload.
- `jti` is a random per-dial identifier that the server records on every successful verification. If the same JWT is replayed, its `jti` is already in the cache and the server rejects it. Once the JWT's `exp` passes, the token is expired anyway, so the cache no longer needs to remember that `jti` and the entry can be dropped. A short `exp` (60 s) therefore bounds the cache: at any moment it only holds `jti` values from the last minute of traffic per tenant.

**Clock skew.** JWT verifiers accept a configurable tolerance on `exp` / `iat`; default ±30 s. In NTP-synchronized environments this is comfortable.

## Rotation and revocation

The two credentials that may be revoked and/or rotated: registration token and ServiceAccount token. Sections below show how that can be done from the perspective of both sides.

### On the remote-side

- **Delete `TenantConnection`:** cut off one Connection.
- **Rotate the registration token** by deleting the registration token Secret: the remote providers agent mints a new `(tokenID, HMAC)` into a new Secret. Existing `TenantConnection` objects are unaffected; their delivered SA tokens are independent of the handshake credential. Future handshakes under the old registration token will fail.
- **Delete `Tenant`:** i.e. tenant offboarding. Cascades through all TenantConnection objects, and each TenantConnection's kubeconfig Secret.

### On the PM-side

- **Delete the ServiceAccount(s):** there isn't any real SA token revocation, so the PM-side needs to delete any and all ServiceAccounts the remote-side could have created. Platform admins need to be careful what they allow remote parties to do.
- PM-side cannot rotate or revoke the registration token directly.

## Security considerations

- **The registration token's HMAC secret is long-lived.** Treat it like any shared-secret bearer token: transport out of band, do not log, rotate on suspicion of leak. HMAC-derived per-dial credentials limit replay windows.
- **Trust boundary for TLS to `/connect`.** If `Connection.spec.caBundle` is set, it is the only trust material used; system CAs are ignored at the moment. Providers running the remote providers agent server with private PKI should keep the TLS key across cert renewals so trust doesn't need to be rotated on every renewal.
- **Confidentiality is ensured only through TLS.** The call credential's HMAC provides authentication, integrity (`body_sha256`), and replay protection. But there is no additional encryption for the payload - the kubeconfig being delivered. See [Open questions](#open-questions) on whether we need something more.
- **SA token exposure.** The SA token lives in the kubeconfig Secret on the remote cluster. Treat it as any kube Secret: RBAC-restricted, etcd-encrypted per cluster policy. PM-side cannot enforce that, we just have to accept this trust boundary.
- **Replay protection.** Each `/connect` dial carries a fresh short-lived JWT call credential with a random `jti`. The remote-side rejects any `(tokenID, jti)` it has already admitted within the credential's `exp`.

## Alternatives considered

Alternatives exist for getting a kubeconfig into a remote cluster, but because we specifically want a PM-initiated push, the design space is narrow. We need a bespoke API for this.

## Follow-ups

- (must have) **Integrate with Provider APIs.** We may need a new resource in `providers.platform-mesh.io`, e.g. `ProviderConnectionRequest`, that onboards a remote provider through a Connection. This would be a one-shot procedure. `Provider` kind would then gain `spec.remote` to signal that this is a remote provider. Since `provider-operator` reconciles both `Provider` (in `root:orgs:<Org>:<User>`) and `Connection` (co-located with the ServiceAccount in `root:providers:<Provider.Name>-<Suffix>`), it can mirror the handshake result onto the `Provider` status, and place the registration token Secret next to the `Connection`.
- (easy) **Enable tuning on Tenant.** Make it possible to do manual admission on incoming connection requests, with allow-deny signals. Make it possible to have a maximum number of connections.
- (needs PM-wide decision) **Surface PM identity.** Currently, Platform Mesh doesn't have an instance-wide identity. This could be useful to track which TenantConnection belongs to which PM instance.
- (long-term) **Allow asymmetric network models.** This RFC assumes that both PM- and remote-side are reachable by each other. In reality it might not always be the case - PM may be private while remote is public (PM needs a tunnel), or remote may be private while PM is public (we need the reverse of this RFC's flow).
- (stretch) **Allow optional OIDC.** Publicly-available PM could present its OIDC configuration to the remote-side when defining a Tenant. Authentication would be handled that way.

## Open questions

**Q: Is it enough to rely only on TLS for payload encryption?** This RFC sends kubeconfig material in the request body in cleartext. Whatever terminates TLS will see it. Is that a problem? Maybe, it depends on trust boundaries. We could add payload-level encryption as a follow-up if needed.

**Q: How does the remote-side keep up with kcp's CA rotation?** `remote-providers-agent-operator` is the one that keeps the SA tokens alive. But if PM rotates its kcp CAs, the controller needs to be notified about that so that it can roll over safely. ClusterCachedResource for KcpCAs?

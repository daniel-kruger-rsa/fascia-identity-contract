# Fascia Identity API

The identity service of the Digital Community Passport (DCP). It serves the public keys and
revocation lists that let anyone check a passport holder's membership claims, verifies a
presented request for a host that does not run its own verifier, and holds the register of
communities.

It issues nothing and stores no member's key or claim. Claims pass from a steward's phone to a
member's phone; the service first sees one when a member presents it, and checks it with public
keys alone.

**Contract:** [identity.v1.yaml](identity.v1.yaml). Where this page and the contract disagree,
the contract wins.

**Production:** `https://identity.fascia.network`


**Host**, used throughout: a platform that builds the passport into its own app. Its members'
phones hold the passports; the host's backend relays their requests and holds a host key.

## Who calls what

| Caller | Credential | May call |
| --- | --- | --- |
| Anyone | none | `/health`, `/.well-known/fascia-identity`, a community's keys and revocation list |
| A host's backend | host key | verify, publish a revocation list, hand over a community's key |
| A Fascia rail service | service key | audit entries |
| The operator | operator key | create a community, suspend or reactivate one |

Keys are bearer tokens: `Authorization: Bearer <key>`. A host key is issued per host and held
server-side. It is never in an app bundle, never in a browser, never in a log.

## The presentation

A member's phone attaches a presentation to every request it makes to a Fascia service, and to
any request to its host that the host wants to verify. It is one header:

```
Fascia-Presentation: v1.<canonical JSON>.<signature>.<claims>[.<disclosures>]
```

Each part is base64url without padding.

| Part | Content |
| --- | --- |
| Canonical JSON | `{ v, aud, method, path, body_sha256, iat, nonce, key, claims_sha256 }` in RFC 8785 form. See `schemas/presentation.json` |
| Signature | By the phone's device key (`key`, a `did:key`) over the canonical JSON's bytes. Ed25519, or ECDSA P-256 as raw `r‖s` with low `s` |
| Claims | One DAG-CBOR array of chains; each chain an array of UCAN 1.0 delegations (`ucan/dlg@1.0.0`), root first. `claims_sha256` in the JSON is the SHA-256 of these bytes |
| Disclosures | Optional (0.8.0). The details the member chose to show from selectively disclosed credentials: a DAG-CBOR array of disclosures, each base64url(JSON `[salt, name, value]`). `disclosures_sha256` in the JSON is the SHA-256 of these bytes, and is there exactly when this part is. A verifier accepts a disclosure only if its SHA-256 is among the `sd` digests of a credential presented alongside |

The header is at most 8,192 bytes and carries at most four chains. `aud` names the service the
request is for, so a presentation made for one service is refused by every other. `nonce` makes
it single use. `iat` must be within a minute of the receiver's clock, allowing two minutes of skew.

### The nine checks

Every receiver runs the same checks, in this order, and stops at the first failure.

1. **Host key** resolves to a host (Fascia services only).
2. **Form:** the header parses, is canonical, is within the limits.
3. **Audience:** `aud` is the receiver's own.
4. **Freshness:** `now - 180 <= iat <= now + 120`.
5. **Replay:** the `(key, nonce)` pair has not been seen.
6. **Binding:** `method`, `path` (with query, byte for byte) and the body's SHA-256 match the request received.
7. **Signature:** the device key's signature verifies, and the claims hash to `claims_sha256`.
8. **Claims:** every chain is rooted in a key the community's register lists, and passes the Fascia profile rules below.
9. **Revocation:** no claim or key in any chain is on that community's revocation list.

### The Fascia profile

UCAN lets any holder pass on what it holds. These rules sit on top of UCAN's own:

- A chain's first link is issued by its subject, and the subject is an `active` or `retiring` key of the community named in `meta.fascia.community_id`.
- Each link's issuer is the previous link's audience; the last audience is the presenting key.
- Every link is in date, no link outlives its parent or its type's longest life.
- Only a chain ending in `/fascia/member` proves membership.
- Every link names the same community.
- Only the community's agent, or a steward under an `issuer` link, may name a different `dcp_id` from the link above. Everyone else's delegations carry their own.
- A membership chain is: an optional `issuer`, one `membership`, an optional `device`, an optional `session`. Four links at most.
- Ring and role never widen down a chain. `sender` ranks with `member`.
- Only the community's agent names a `steward` or a `sender`: either role appears only on a chain's first link. A `sender` may ask for a send grant and nothing else (0.10.0).

The seven claim types and their fields are in `schemas/claim-meta.json`.

## Endpoints

### Discovery

```
GET /.well-known/fascia-identity
```

```json
{
  "aud": "https://identity.fascia.network",
  "schema_versions": [1],
  "curves": ["Ed25519", "P-256"],
  "claim_envelope": "ucan/dlg@1.0.0",
  "freshness_seconds": 60,
  "skew_seconds": 120,
  "max_presentation_bytes": 8192,
  "max_chains": 4,
  "list_refresh_seconds": 300,
  "list_max_age_seconds": 86400
}
```

Every Fascia service serves the same document at the same path, with its own `aud`. A phone reads
it to know what to name.

### A community's keys

```
GET /v1/identity/communities/{community_id}/keys
```

```json
{
  "community_id": "6f1c2a9e-4b7d-4e8a-9c21-7d4e5f6a8b90",
  "status": "active",
  "keys": [
    { "key": "did:key:zDn...new", "state": "active", "since": 1793779200,
      "handover": { "from": "did:key:zDn...old", "at": 1793779200, "sig": "..." } },
    { "key": "did:key:zDn...old", "state": "retiring", "since": 1785830400, "retire_after": 1809331200 }
  ],
  "updated_at": 1793779200
}
```

Public, with an `ETag` and `Cache-Control: max-age=300`. A `retiring` key still roots chains until
`retire_after`, so claims it signed stay valid while they last. A suspended community's claims fail
check 8.

### A community's revocation list

```
GET /v1/identity/communities/{community_id}/revocations
```

The signed list in `schemas/revocation-list.json`. A community with nothing revoked answers `seq`
0 and no entries. Served `no-cache` with an `ETag`: revalidate every 300 seconds, and stop trusting
a copy you could not refresh for 24 hours.

A `claim` entry fails any chain containing that claim. A `key` entry fails any chain in which that
key issued or received a link, so revoking a steward's key revokes everything the steward issued.

```
PUT /v1/identity/communities/{community_id}/revocations       (host key)
```

The host relays a list a steward's phone signed. It is accepted on its own signature, by the
community's agent with an empty `proof` or by a steward with its `issuer` delegation as `proof`,
and only if `seq` grows and every entry still in date is kept. Answers `{ "seq": 43 }`.

### Verify, for hosts

```
POST /v1/identity/verify       (host key)
```

```json
{
  "presentation": "v1.eyJ...",
  "method": "POST",
  "path": "/functions/v1/call-token",
  "body_sha256": "...",
  "aud": "https://host.example"
}
```

`aud` must be the host's registered audience: ask for it to be registered when your host key is
issued. That stops a host from checking, or using up the nonce of, a presentation meant for a
Fascia service.

The answer is always `200` when the call itself was well formed:

```json
{
  "ok": true,
  "dcp_id": "dcp:k4x2...",
  "key": "did:key:zDn...",
  "memberships": [
    { "community_id": "6f1c...", "role": "member", "ring": 2,
      "claim_ids": ["..."], "expires_at": 1801555200, "via": ["issuer", "membership"] }
  ],
  "standing": [],
  "locality": null
}
```

or `{ "ok": false, "error": { "code": "claim_revoked" } }`.

### Audit, for Fascia services

```
POST /v1/identity/audit       (service key)
```

Batches of up to 1,000 entries. The service replaces each `dcp_id` with a pseudonym that changes
every 30 days before it stores the row, deletes the key that made the pseudonym when those 30 days
end, and deletes the row after 90 days.

### The register

```
POST /v1/register/communities                       (operator key, or host key with an approval)
POST /v1/register/communities/{id}/status           (operator key)
POST /v1/register/communities/{id}/keys/handover    (host key)
POST /v1/register/communities/{id}/parent           (host key)
POST /v1/register/communities/{id}/parent/end       (host key)
PUT  /v1/register/communities/{id}/listing-optins   (host key)
PUT  /v1/register/communities/{id}/approval-right   (operator key or host key)
PUT  /v1/register/communities/{id}/documents        (host key)
PUT  /v1/register/communities/{id}/areas            (host key)
GET  /v1/identity/communities?within={area_id}      (public)
GET  /v1/identity/communities/{id}/documents        (public)
GET  /v1/identity/communities/{id}/documents/{hash} (public)
```

A community is created with its agent's first key and that key's signature over
`{ name, first_key }`. A handover `{ from, to, at, sig }` is signed by the current active key; the
old key becomes `retiring` for 180 days.

**Hierarchies.** A community may sit under one parent: a federation, its regions and their local
chapters, for example. Both Community Agents sign `{ child, parent, at }`;
either side ends the link by signing `{ child, parent, at, end: true }`. A tree is at most five
levels deep and has no loops. A parent never admits members into a child. A link may carry
`basis`, how the parent was chosen (`area`, `address`, `name` or `leader`, fascia-design
decision 39); both sides then sign `{ child, parent, at, basis }`.

**Registration approved by an ancestor** (0.12.0, fascia-design decision 37). The KRC grants a
community the right to approve registrations below it:
`PUT /v1/register/communities/{id}/approval-right` with `{}` under the operator key, or
`{ end: true }` to withdraw it. A holder that may pass it on gives it to a community directly
below, with its active key signing `{ community_id, parent, may_pass, at }`, and withdraws it
signing `{ community_id, parent, at, end: true }`. Withdrawing a right withdraws everything
passed on from it; a passed right ends with the link it rests on, and is paused while any
community in its chain is suspended. Registrations already approved stay.

The approver then files a registration under a host key: `POST /v1/register/communities` with
`{ name, first_key, parent, proof, approval: { approver, at, basis?, sig } }`. The new
community's first key signs `{ name, first_key, parent }`; the approver's active key signs
`{ name, first_key, parent, approver, at }`, with `basis` when given. The parent is the approver
or a community below it. The answer is `201 { community_id, parent }`. Refusals:
`403 approval_not_permitted` (no right, or paused), `422 approval_invalid`,
`422 hierarchy_invalid`, `409 key_in_use`.

The keys response carries `parent_link: { approver, basis }`, `approval_right: { granted_by,
may_pass, at, in_force }` and `placed_below`: communities that an approver higher up placed
directly under this one, which it never signed for. Its custodian may end any of those links.

A member holds one card, from their own community. `/verify` adds `within` to each membership:
the communities above it, nearest first, stopping below a suspended one. The keys response carries
`parent` and `listing_optins`. A listing opened at an ancestor reaches a member only if the
member's community opted in to that ancestor; `listingReaches` in `@fascia/dcp-verify` decides it.

**Rings.** Every service that publishes something to members (listings, campaigns, events) uses
one ring definition (fascia-design decision 19), and `@fascia/dcp-verify` 0.2.0 carries it:

| Ring | Who it reaches |
| --- | --- |
| 1 | Members of the item's community |
| 2 | Ring 1; members of communities below it that opted in to its listings; members of up to three other communities its publisher belongs to and named |
| 3 | Ring 2; any holder of a valid membership card, where a steward has opened ring 3 for the community; never a dark community |

`reachOf(registry, identity)` turns a verified request into what its cards reach (`own`, `above`,
`carded`). `reaches(reach, { community_id, ring, named }, { ring3Open })` returns the ring an item
reaches the viewer through, or 0. `publishProblem(identity, { communityId, ring, named })` checks a
publisher's choice: a ring of 1 to 3, names only at ring 2 or 3, at most `MAX_NAMED_COMMUNITIES`,
none repeated, not the item's own, and a card presented for each. Geography narrows a ring and is
the service's to apply.

**Opening ring 3** (0.9.0). Ring 3 is closed until the Community Agent opens it:
`PUT /v1/register/communities/{id}/ring-3` with `{ open, at, sig }`, signed by the active key over
`{ community_id, ring_3, at }`. A later `at` replaces an earlier one (`409 ring_3_stale` otherwise),
and a suspended community may close ring 3 but not open it. The keys response carries
`ring_3: { open, at, key, sig }`, or null when never set. `ring3Open(registry, id)` in
`@fascia/dcp-verify` 0.4.0 answers true only for an active community whose latest setting is open;
a service passes it to `reaches` as `ring3Open`. While it is false, a ring 3 item reaches what a
ring 2 item reaches. A dark community never opens it.

**The publishing policy** (0.11.0). The member picks the reach; the community's policy caps it.
`PUT /v1/register/communities/{id}/policy` with `{ max_ring, review_from, at, sig }`, signed by the
active key over `{ community_id, policy: { max_ring, review_from }, at }`. `max_ring` (1 to 3) is the
highest ring a member may publish at; `review_from` (2, 3 or null) the ring from which a steward
reviews a member's item before anyone else sees it, never above `max_ring`. A later `at` replaces
an earlier one (`409 policy_stale`). The keys response carries `policy: { max_ring, review_from,
at, key, sig }`, or null for the default (`max_ring` 3, no review). It binds members only.
`communityPolicy(registry, id)`, `policyProblem(policy, { ring, steward })` (code `ring_capped`) and
`reviewNeeded(policy, { ring, steward })` in `@fascia/dcp-verify` 0.6.0 apply it.

**Credentials.** Beside membership cards, a community issues credentials of any type, in three
families: badges, following Open Badges 3.0; ratings; and ID credentials, lined up with the EU's
person identification data and ISO mobile documents. A credential schema names its `family` and
may name the `w3c_type` its credentials would carry if exported. A credential names its type in
`schema` (`name/version`, such as `example.reputation-rating/1`) and pins the schema document the
community published in the register with `schema_hash`; a computed credential also names the
policy profile it was produced under in `policy_hash`. `claims` is what the card says: up to 32
snake_case entries of strings, integers, booleans or short arrays, at most 2,048 bytes. A card
lasts at most 365 days, cannot be passed to another device, and is revoked like any card. Its issuer
sets its `ring`, where it counts: 1, only in the issuing community; 2, in any community the member
belongs to; 3, with any community that trusts the issuer. A credential issued without a ring
reaches 1. `acceptCredential` checks the ring first, from the receiving community (`home`) and
the memberships presented in the same request (`context.memberships`). An
issuer link may carry `may_issue_schemas` to appoint a steward for some types only.

Documents are addressed by the SHA-256 of their canonical JSON and never change. A trust list is
revised by publishing a new edition under the same `list` name: **its current edition is the
newest document with that name published by that community**, the last match in
`listDocuments`, which answers oldest first. A service can subscribe to a list by community and
name (`subscribe` in `acceptCredential`, resolved by the registry cache) instead of pinning a
hash. `/verify` adds
`credentials`: issuer, type, claims and the levels above the issuer. Whether to accept one, and
what it grants, is the receiving service's policy. There is no network-wide default trust:
`acceptCredential` in `@fascia/dcp-verify` trusts the service's own hierarchy (`home`: every
community sharing an ancestor with it), issuers it names, and issuers on the signed `trust-list`
documents it subscribes to; it also applies pinned schemas or policies, a maximum age, a minimum
`assurance` for identity cards (`in_person` < `document_chip` < `government_record`) and a grant
mapping.

**Home areas.** A community may name up to 20 official Fascia Places areas as its home area:
Cedar Lakes Homeowners Association its sub-place, a chamber a metro. The agent signs
`{ community_id, areas, at }`, each area `{ area_id, generation, country }`; an empty list clears
it, and a community that must not be found by place names none. The service checks every area
with Places under its own Places host key (`PLACES_URL`, `PLACES_HOST_KEY`) and stores the level,
name and ancestors Places gives, so the keys response carries `areas` and a search needs no
Places call. Places is told only the area, its country and its generation.

`GET /v1/identity/communities?within={area_id}` answers the active communities whose home area
is that area or lies under it, with the areas that matched; add `generation` to keep to one pack.
Community names are not in the register, so a host shows the names it knows. A home area never
makes anyone a member and does not change rings: it only helps people find a community.

**Resident credentials.** A community can vouch that a member lives in an area with a credential
of type `fascia.resident/1`, whose schema the KRC publishes (a badge). Its claims are `area_id`,
`generation`, `level` (`ADM1` to `ADM4`, `MP` or `SP`, never a structure), `ancestors` (copied
from Places when issued) and `basis` (`known_to_steward`, `visit` or `document`). Issue it for 12
months, ring 2 by default. A receiver that passes `withinIssuerHome: true` to `acceptCredential`
accepts it only when one of the issuer's home areas is the credential's area or one of its
ancestors, in the same generation: so a community vouches only inside its own home area, and one
with no home area cannot vouch at all. The refusals are `outside_issuer_home` and `area_missing`.
Ask for the coarsest level that does the job. The self-issued `locality` claim stays: it is the
member's own word, and a resident credential is a community's.

## Errors

`{ "error": { "code", "message" } }`. Switch on `code`, never on the status alone.

| Code | Status | Means |
| --- | --- | --- |
| `host_key_invalid` | 401 | No host key, or not one we issued |
| `presentation_missing` | 401 | The request carried no presentation |
| `presentation_malformed` | 400 | It does not parse, is not canonical, or has an unknown version |
| `presentation_too_large` | 400 | Over 8,192 bytes or four chains |
| `audience_mismatch` | 401 | It was made for another service |
| `presentation_stale` | 401 | Signed too long ago or in the future. `server_time` says the receiver's clock; correct and retry once |
| `presentation_replayed` | 401 | Its nonce was used. Sign again |
| `request_mismatch` | 401 | Method, path or body changed after signing. A relay that rewrites requests causes this |
| `signature_invalid` | 401 | The device signature fails, or the claims are not the signed ones |
| `claim_invalid` | 401 | A chain breaks a rule; `rule` names it. If the rule is `time`, renew |
| `claim_revoked` | 401 | A claim or key in the chain is revoked |
| `identity_unavailable` | 503 | Revocations could not be confirmed. Retry later |
| `ring_denied` | 403 | Valid, but the member's rings do not reach this record (rail services) |
| `audience_not_registered` | 403 | Verify named an audience that is not the host's |
| `revocation_malformed`, `revocation_signer_invalid`, `revocation_seq_stale`, `revocation_not_superset` | 400, 403, 409, 422 | A revocation list was refused; see the contract |
| `link_invalid`, `hierarchy_invalid`, `optin_invalid` | 422 | A parent link or opt-in was refused: a signature or time is wrong, the tree would loop or exceed five levels, or an id is not an ancestor |
| `link_unknown` | 404 | The community is not linked to that parent |
| `approval_invalid`, `approval_not_permitted` | 422, 403 | A registration approved by an ancestor was refused: the approver's signature or time is wrong, or it holds no right to approve, or the right is paused |
| `right_invalid`, `right_stale`, `right_unknown` | 422, 409, 404 | Passing or withdrawing the right to approve was refused: a signature or time is wrong, the community is not directly below, a newer setting is in place, or there is no such right |
| `document_malformed`, `document_invalid` | 400, 422 | A document was refused: wrong shape, a fraction, over 16 KB, or not signed by the community's active key |
| `document_unknown` | 404 | No such document |
| `key_in_use` | 409 | That key already belongs to a community (`community_ids` names it); a key belongs to one community only |
| `areas_invalid`, `area_unknown` | 422 | A home area was refused: a signature or time is wrong, or Places holds no such official area for that country and generation (`area_ids` names them) |
| `community_suspended` | 422 | A suspended community cannot change its home area |
| `places_unavailable` | 503 | Places could not be asked, so the areas were not checked. Retry later |
| `community_unknown` | 404 | No such community |
| `not_found` | 404 | No such path, with or without a key |

## What a host must do

- **Keep the host key server-side.** The phone calls your backend; your backend adds the key.
- **Relay requests unchanged.** The phone signed the method, the path with its query, and the body. Change any of them and the request fails.
- **Store the `dcp_id` only.** Never store a member's claims, keys or presentations.
- **Switch on `error.code`.**
- **Prove your own verifier against the vectors** if you write one: every file in `vectors/` gives a request, the state to load and the expected result.

## Conformance vectors

`vectors/` holds 49 cases: 9 that must pass and 40 that must fail with the named code and rule.
They are deterministic: fixed keys, fixed nonces, a fixed clock. A verifier that gives the expected
result for every step of every file conforms.

## Versioning

`info.version` moves on every change to the document, the schemas or the vectors. A new field,
endpoint or response is a minor version; editorial changes are a patch. Breaking changes do not
happen inside v1: the path carries the major version. The service reports the version it implements
in the `x-identity-contract` header on every response.

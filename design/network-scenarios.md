# Future multi-site network scenarios

Status: exploratory design considerations, not an implementation plan.
Grotterie initially operates as a single site; no site federation or
multi-site network is required in its first release. The
[main design](./README.md) defines current privacy and trust boundaries.
Use these examples to review early design choices and avoid unnecessary
single-site assumptions, not as a reason to implement federation features or
protocol infrastructure before they are needed.

## Starting point

Think of each independent installation as a site, and each approved pairing
as a connection between two sites. A site may eventually have several direct
connections. Different connections can have different scopes, permissions,
version-based trust states, and stewards' decisions; trust is not inherited
through a mutual connection. A candidate multi-hop route can still be
considered for a specific request, but only when every adjacent pair
explicitly allows it and every intermediate site actively participates in
authorization. This does not grant transitive trust or general access.

For example, the lines below represent explicit, direct pairings:

```text
A -- B -- C -- E
     |
     D -- F
```

In the scenarios below, joining the same network does not automatically grant
access to a site, its members, or its data. Site pairings and user-account
links are separate concepts. Multi-hop access is a future design option, not
an initial-release feature or an automatic consequence of being connected.

## Scenarios to consider

### A connects to an already-connected site

A's steward and B's steward agree to pair. B already has its own pairings
with C and D; C is paired with E, and D with F.

- A and B have only the permissions they agree to for their own connection.
  Their pairing does not create A–C, A–D, A–E, or A–F pairings, and C–F do
  not become trusted by A merely because B knows them.
- Existing B–C and B–D agreements do not grant C or D access to A. Similarly,
  C's connection to E and D's connection to F do not change any other site's
  permissions.
- Pairing must not automatically reveal B's list of connections, member
  directories, or personal details. People might voluntarily disclose
  connections outside the system; this is not a guarantee of anonymity.
- A request routed through B to another site does not make that site a direct
  peer of A or reveal the rest of B's network. Each site on the proposed route
  must explicitly approve forwarding the request to its next neighbor.
- If introductions are considered, decide who may propose them, what
  information may be disclosed, and how the involved stewards explicitly
  approve the relevant pairings and relay scopes.

### Branches, chains, and indirect interactions

A person on A may want content hosted on E, with the request following
A–B–C–D–E. This is a candidate multi-hop access model, not an implemented
capability.

- Every adjacent pair on the chosen route must have an active trust
  relationship and explicitly permit the request to pass through. In this
  example A trusts B; B trusts A and C; C trusts B and D; D trusts C and E;
  and E trusts D. A does not thereby gain a direct pairing with E or general
  trust in C and D.
- Every intermediate site actively checks and forwards authorization for
  the current request. E must authenticate and authorize the individual user
  for the requested content as well as verify the route. The mechanism for
  proving the path and user's identity is undecided.
- Consider a maximum hop count for shared content. The sharing user could
  choose the limit, or a site manager could cap it in the site-connection
  settings; one hop means traversing one site-to-site connection from E to A.
  A limit only bounds eligible routes and does not replace per-hop trust or
  authorization. If both controls exist, the recommended rule is to enforce
  the lower limit; whether to offer one or both controls remains open.
- For media, E sends the file directly to the viewer after route
  authorization. Intermediates do not proxy, cache, or store the file bytes.
- If any site on the route is down, outdated, or no longer authorizes the
  request, that route fails closed. Access requires another independently
  trusted and authorized route with every hop available and current; an
  alternate route cannot bypass a revoked pairing, scope, block, or audience
  restriction.
- How much request metadata each intermediate can see, and how to keep
  hop-by-hop checks timely without weakening authorization, need design.

### Closed loops and multiple paths

Suppose A and C later pair directly. There are now two paths between them:
A–C and A–B–C. A larger network can have many such loops.

- An approved A–C pairing is independent of A–B and B–C. No site gains
  additional permissions because there is a second path.
- Future protocol design needs to account for duplicate deliveries,
  conflicting copies or updates, ordering, and forwarding loops. Stable
  identities and origin authority are intended to help, but the mechanism
  remains to be designed.
- Each alternate path is evaluated independently and must not bypass a
  revoked pairing, a block, a scope restriction, a stale-version restriction,
  or a recipient's privacy settings. If no complete valid path exists,
  access is unavailable until one does.

### Different trust, versions, and outages

B might trust A for events but not DMs, have a different agreement with C,
and suspend D because D is outdated or unreachable.

- Evaluate the relevant direct connection independently on each side.
  Trust in one neighbor is not evidence that another neighbor is current,
  safe, or allowed access. A site's self-reported version is not proof.
- Consider updates, incompatible versions, a site temporarily offline,
  revoked pairings, changed scopes, site or user blocks, and an operator
  deleting or restoring a site.
- Decide how pending activities, deletions, and permission changes are
  reconciled after recovery. Recheck current trust, authorization, and
  audience before any queued delivery; do not promise recovery of data a
  site was never authorized to receive.

### Linked accounts across more than two sites

One person may have an account on A, B, and C. They can explicitly link
accounts as described in the main design; site pairing does not itself link
accounts, and a linked account is not a shared login.

- Consider A–B and B–C account links when A and C are not paired, and the
  case where all three sites are paired. Which associations are displayed
  on each directly connected site must follow the agreed audience, scopes,
  blocks, and the person's informed consent. A chain of links does not
  create a new account link or site pairing by itself.
- Confirm each account relationship and explain who will see it before
  disclosure. Real names and other personal profile details remain hidden
  across sites by default; even aliases and visible relationships can make
  someone identifiable.
- Consider one account being unlinked, suspended, deleted, recovered, or
  restored while other links remain. Determine which associations need
  updating and how offline sites learn about revocation. Previously seen or
  retained information cannot be reliably recalled.

### Shared occasions and surprise gifts

Suppose B hosts an event involving people on A and C. A recipient has a
linked account on C, while someone else on C is also an eligible gift-giver.

- While the surprise is hidden, the event origin must not deliver the
  recipient's hidden gift items, claims, or discussions to a separate site
  that hosts one of the recipient's known linked accounts, even if another
  eligible participant uses it. No alternate connection changes that rule.
- Consider whether and how the eligible gift-giver on that site can
  participate without replicating hidden data to their own site. This is
  unresolved; do not assume relaying, remote viewing, or a workaround.
- Consider a link being created after information was already delivered,
  an account being unlinked before reveal, and one site being offline when
  a reveal or membership change happens. Previously seen information cannot
  be made secret again. Design disclosure, authorization and recovery
  behavior before allowing these scenarios.
- The hosting site still needs to store coordination data; access controls
  protect it from the recipient's accounts, but an operator of a site that
  stores data can access that site's storage. Pair only with trusted stewards.

### Files and profile information

Even when multiple paths exist, sites exchange structured data through the
validated site-to-site API and share media as links, not binary files or
automatic previews. An upload remains hosted by its owner's site and that
site controls access when someone follows the link. For protected media, the
hosting site must authenticate and authorize both the individual user and
every site on the selected route. Each intermediate site must participate in
the current authorization check. After approval, the hosting site sends the
file directly to the viewer; intermediates do not relay, cache, or store
file bytes. A link or site pairing alone grants no access. The token or
other credential handoff for proving the route and user remains an
implementation decision.

Real names, birthdays, avatars, and other personal profile fields are not
shared with connected sites by default. Deliberately shared posts or links
may reveal personal information, and connected-site relationships can reveal
social connections even when profile fields are hidden.

## Questions before any network implementation

- Which content types and scopes may use hop-by-hop routes, and what
  site-level and user-level consent and authorization are required at every
  step?
- What can stewards and members see about neighboring sites and network
  topology? How is that information revoked or limited?
- How should independent per-connection trust, protocol versions, blocks,
  and scope changes apply when multiple routes exist?
- How should each hop prove the full route and user authorization to the
  hosting site, and what request metadata can intermediates observe?
- Should hop limits be set by the person sharing content, by site managers in
  connection settings, or both? How should those limits combine?
- How will activities and permissions reconcile after duplicate delivery,
  site outages, revocation, restores, and partial network splits?
- How are multiple linked accounts, sensitive profiles, gift surprises, and
  past disclosures handled across changing site relationships?

# Grotterie: a private home for a family and their circle

Status: independent product design, in discovery; not yet implemented.

This folder is self-contained and can be copied into a new workspace. Start
with this document for product goals, boundaries, and open questions; see
the [wishlist workflow design](./wishlist-workflows.md) for detailed
wishlist, event, and gift-planning behavior, and the [deployment design](./deployment.md)
for the desired Ansible workflows and operational lessons. The
[multi-site scenarios](./network-scenarios.md) explore future connected-site
networks without committing to their implementation. These documents carry
forward relevant earlier design thinking but assume no application code,
playbooks, or infrastructure already exist.

## Purpose

Grotterie is a private social space for chat, shared occasions, wishlists,
and surprise-preserving gift coordination:

> One install serves **one family and the friends and relatives around it**,
> typically 5–150 people who mostly know each other offline.

A later stage may let separate installs (for example, two branches of a
family, or two friend groups) connect into a **distributed social web** of
trusted installs. Federation is a future direction, not part of the initial
release; foundational decisions should leave room for it while protecting
privacy.

## Design principles

1. **Trust, not governance.** Participants know each other. Resolve conflict
   with a small number of human stewards, not elections, quorums, or
   participation-weighted votes.
2. **Invite-only, always.** No public discovery, no public registration, no
   strangers. Joining requires an invitation from an existing member.
3. **Surprises are the core feature.** By default, an item owner cannot see
   its claims or gift discussion, locally or across installs, until a reveal.
   Any event option to make them visible earlier must be explicit at creation
   and clearly disclosed to participants.
4. **Warm, low-friction, family-safe.** Supports non-technical relatives,
   children, and people who only show up around holidays.
5. **Small to run.** One install must stay cheap to self-host on a single VM.
   Ansible is the desired deployment automation; the application stack is
   undecided. No external SaaS is required.
6. **Federation-ready, not federation-first.** Use portable identifiers and
   explicit authority rules now; add the protocol later.
7. **Privacy by default.** Email addresses are never shown to other members.
   Real names and other personal profile details are not shared with connected
   sites by default. Anything else that leaves the install (GIF search, link
   previews, federation) is opt-in or proxied.

## Non-goals

- Public events, public groups, a public directory, or search across strangers.
- Open federation with arbitrary servers (only explicitly paired installs).
- Group voting, participation-weighted votes, elected moderators, and
  member-count bands.
- A general-purpose social network; there is no follower graph or public feed.
- General file attachments in chat.
- File uploads, attachments, or binary media transfers between connected sites.

## Model: the install, circles, and roles

### Install (the "household")

An install is a single community with a name, avatar, and time zone default.
Every account on it belongs to that install. Install settings are managed by
its stewards. The first release supports one family-and-friends community per
install; hosting multiple unrelated communities on one install is out of
scope.

### Roles

| Role | Who | Capabilities |
|------|-----|--------------|
| **Steward** | Install owner(s); one or more, at least one required | Manage install settings, accounts, invitations, circles, holidays, reports, backups; may delete content. Can appoint other stewards. |
| **Member** | Normal adult account | Everything in the product within the circles they belong to. |
| **Guest** | Local account for an occasional relative or friend, not an account on another site | Limited: sees only circles and events they are explicitly added to; cannot invite others or see the install directory. |
| **Managed** | Child or someone who shouldn't hold their own login | Account is administered by a guardian member; guardian approves connections, DMs, and chats; guardian can view the managed user's chats (disclosed in the UI). |

Account recovery is a steward action, not a support ticket. Sign-in methods
should support at least one non-Google option (such as a passkey or emailed
one-time link); Google sign-in is an option, not a required dependency.

### Circles

A **circle** is a named set of people with its own space: chat, posts, and
media. Examples: *Immediate family*, *Cousins*, *Book club*, *Smiths + Joneses
Christmas*.

- Any member can create a circle; the creator is its **host** by default and
  can hand that over. A circle has one or more hosts, not an election.
- Joining is by invitation, shareable link, or request. When creating a link,
  the host chooses whether an existing, signed-in account on the install can
  join immediately or must request approval. That choice is fixed for that
  link; changing it requires creating a new one. A visitor without an account
  must sign in or complete the normal invitation-only account registration;
  a newly registered account must request to join and cannot use the existing
  link to bypass approval. Site stewards (site admins) are notified when
  someone registers through a circle or event invite.
- Hosts can rename, remove members, mute members temporarily, pin posts, set
  a content warning on a post, and delete the circle.
- Stewards can intervene anywhere in the install (for example, a host who
  has left or is absent).
- No size limit beyond install capacity. No moderator ratio.
- Every account belongs to a default install-wide circle (*Everyone*) unless
  the steward disables it. Guests are excluded from it.

### Visibility

- By default, non-guest members can find one another in the install directory,
  even when they do not share a circle. Guests do not see the install
  directory.
- Each member controls which profile fields are visible: name, username,
  avatar, bio, birthday or celebration date, and circle memberships. Email is
  never visible to other members. Directory visibility does not make every
  profile field visible.
- Local visibility settings do not automatically grant cross-site visibility;
  personal profile information is hidden from connected sites by default.
- Blocking and muting are personal controls
  ([Social features](#social-features)).

## Core features

These are product goals, not a finalized specification. Details not
described here remain open for discovery.

### Wishlists and gifting

- Preserve the detailed [wishlist and event workflows](./wishlist-workflows.md)
  as product goals, subject to Grotterie's privacy and federation rules.
- Personal wishlists (private or shared per-wishlist with an account-only
  link to owner-selected members by default; owners may enable warned,
  read-only access for anyone with the link), event wishlists, item
  priorities, prices, links, images, and imports (copies, no claims carried
  over).
- Claims and gift discussions are hidden from the item owner by default.
- Each event configures whether the owner can see claims and discussions, and
  whether there is a reveal (automatic at event end, a chosen time, or
  organizer-triggered). The setting is fixed when the event is created.
  Archiving an event does not itself reveal hidden gifts or discussions; the
  configured reveal still governs.
  Posters are warned when a comment will become visible to the owner.
- Multiple claims on one item produce a visible warning in the UI and notify
  the other claimants.
- Eligible participants can add gifts they obtained that are not on the
  recipient's event wishlist when the event organizer allows it. The organizer
  decides per event whether this is allowed when the requested wishlist is
  owner-only. Each addition is clearly labeled as participant-added, not
  requested by the recipient, and attributed to its contributor as claimant.
  These additions are hidden from the recipient during the surprise period
  and follow the event's gift-reveal settings.
- **Family additions** proposed for Grotterie:
  - *Whole-family gift pooling*: one claim can be marked as "group gift" with
    contributors and amounts, hidden from the owner like other claims.
  - *Recipient size/preference notes* per wishlist (shoe size, colors,
    allergies), visible to circle members.
  - *Thank-you notes*: after a reveal, the owner can mark an item received
    and send a note to the giver.

### Events

- Events are **invite-only**: invitation by person or circle. Install-wide
  events are visible to every non-guest member of the install. Examples:
  the family Christmas, Thanksgiving, a reunion.
- Organizers can archive or unarchive events. Event deletion is recoverable
  for 30 days by any event organizer or a steward, then removes the event
  from the active site; an older site backup may still contain it. Individual
  event wishlists are linked from both the event and their owners' archives.
  Deleting the event removes its live link from each wishlist and adds a
  "Deleted event" tag; restoring it restores the link and removes the tag.
  Deletion does not reveal hidden gift claims or discussions; the configured
  reveal still governs. Event chat is read-only in participants' archived
  event history while deleted. During the 30-day recovery window, each
  participant may save a space-efficient copy to their own archive; saved
  copies remain after event deletion, while unsaved history is removed.
  Restoring the event reactivates its original chat for current members;
  saved personal copies remain read-only. Notify current event members when
  the event is deleted or restored.
- Holidays are configured by stewards per install (which holidays, which
  recurrence, regional variants). An initial template can include Christmas,
  Valentine's Day, Mother's Day, Father's Day, Thanksgiving, Easter,
  Halloween, New Year's Day, Hanukkah, Eid al-Fitr, and Diwali. Members
  choose which holiday events appear in their list. The template is not
  fixed, since families observe different occasions.
- Regular events can enable RSVPs (going / maybe / not going / no response).
  "Not going" never removes membership or access.
- **Birthday and unbirthday events** can be auto-generated,
  invite-only, with automatic invitees (people and circles), owner-controlled
  visibility, and an empty event wishlist populated by optional imports.
  Their default calendar and search visibility is the owner and invited
  participants, not the public.
  The owner can choose the celebration date and whether later circle
  joiners are invited; imports do not include claims or gift discussions.
- **Gatherings** are potluck-style shared contribution lists.
  They can follow a circle or an explicit invite list, with RSVPs, claims
  that count once the claimant is "going", and a dedicated chat.
- Event time zone defaults to the install's; the organizer can change it.
  Reveal-at-event-end uses the event's time zone.

### Chat

- **Direct messages** and **multi-person chats**, **event chats**, and
  **circle chats**, with edit, delete, reactions, read status (opt-in),
  mentions, notifications, themes, and GIFs. Authors can edit or delete
  their own messages without a time limit; edited messages are marked.
- Direct messages between two members need no connection handshake: members of
  the same install can message each other unless blocked. Connection requests
  apply to **cross-install** contacts (see [Federation](#federation-roadmap))
  and guests.
- Multi-person chat adds follow the "adder must be able to message the
  added person" rule; add permissions are configurable per chat. A person
  cannot be added if they and any existing participant have blocked each
  other. If two existing participants block one another, remove both from
  that multi-person chat. If either is the chat owner/starter, keep the
  owner/starter and remove only the other participant, regardless of who
  initiated the block.
- Event and circle chats are visible to current members only. Departed
  members' messages remain. On account deletion, messages in active parents
  use generic "Deleted user" attribution; messages under archived event,
  circle, or chat parents have their body removed and retain a generic
  deleted-message placeholder.
- Chat themes have a shared setting and optional personal overrides. Circle
  hosts and event organizers can change their shared chat themes; either
  participant can change a two-person DM's theme, and any participant can
  change a multi-person DM's theme.
- Read status is optional; when enabled, other participants can see who
  read each message. Users can mute chats and configure their notifications.
- Managed accounts have chat restrictions as set by their guardian.
- GIFs: a GIF provider is optional and steward-enabled. Searches go through
  the install's backend so members' IP addresses are not sent to the
  provider. Pasting GIF links always works.
- Chat should feel real-time; the transport and any fallback are to be chosen
  during technical design.

### Circle posts and media

- Circle posts and media are visible only to circle members, and all members
  can contribute. Posts support text, comments, reactions, images, GIFs,
  links, polls, and pinning. Hosts pin posts.
- Media pages aggregate media from chat and posts and allow uploads
  (images, GIF files, documents), albums/folders, search, filtering by type or
  contributor, and sort by date. Family photo albums are the headline use
  case.
- Storage quotas are per install (steward-configured) with per-member usage
  visible, since families will hold many photos.
- Uploads remain owned and hosted by the uploader's site. Connected sites may
  exchange links to media, but not the uploaded files themselves. Local
  access and sharing permissions still apply to anyone following a link.
  For cross-site viewing, the hosting site must authenticate the paired
  requesting site and the individual user, then authorize both for that
  media; neither the site connection nor possession of a media URL is
  sufficient by itself.

### Social features

- **Blocking** is kept but is a personal tool, not a governance one: it
  removes any direct connection, prevents DMs, hides the other user's content
  from the blocker, and prevents the blocked user's interactions in shared
  chats from being shown to the blocker. Existing DM history can be hidden
  or unhidden independently by either side.
- **Reports** go to the steward(s), and to the circle host when the report is
  about content in their circle. A report can be marked "resolved" with a
  note.
- **Moderation** is by hosts and stewards: warnings hidden behind a content
  warning, temporary mute, removal from a circle, deletion. There are no
  thresholds or votes.
- **Notifications**: per-chat mute and configuration; mentions, in-app, browser
  push, and email.

Circle deletion by a host or steward requires confirmation. Any co-host or
steward can restore it within 30 days; after that, it is removed from the
active site and cannot be restored through the application. An older site
backup may still contain it.

## Data and architecture

The programming languages, frameworks, database, web server, storage backend,
and real-time transport are undecided. The application should support a small
self-hosted installation, durable local data and uploads, background
notifications, and future site-to-site communication. A single VM is the
initial operational target, not a restriction on future deployments.

Use the [deployment design](./deployment.md) as the starting point for local
VM development and direct deployment to a remote host.

### Designing with future federation in mind

The first release is a single-site application. When choosing its data model,
identity, authorization, privacy, and APIs, review the
[multi-site scenarios](./network-scenarios.md) and avoid assumptions that
would make future federation unnecessarily difficult. For example, do not
assume that every actor or piece of data must always belong to the same site,
or that local visibility automatically permits sharing elsewhere.

Build what the single-site product needs now: stable account and content
identities, consistent authorization, and clear visibility and surprise
boundaries. Keep these concerns separable so a future design can account for
remote identities, origins, audiences, and permissions. Exact schemas,
identifier formats, and interfaces remain technical decisions.

Do **not** implement multi-site communication, linked accounts, pairing,
network discovery, relays, remote replicas, federation-specific keys,
manifests, outboxes, or protocol machinery in the initial release merely to
prepare for federation. Consider future needs at design time; add such
machinery when federation itself is planned. This reduces avoidable rework
but cannot guarantee that no migration or redesign will ever be needed.

### Candidate federation architecture (uncommitted)

The following are design options to evaluate if federation is pursued, not
requirements for the initial release or commitments to a particular
architecture. The privacy boundaries below are product constraints; the
identifiers, data structures, and protocol mechanisms are candidate ways to
support them.

1. **Public identifiers.** Every shareable entity (user, circle, event,
   wishlist, item, post, message, claim) has a stable, opaque public
   identifier. APIs, URLs, and activities use it; database identifiers can
   remain internal. The identifier format is a technical decision.
2. **Addressable identity.** Each account has a stable, opaque identifier
   and may have a site-qualified federated handle. Use a user-chosen
   federated alias rather than automatically disclosing a local username or
   real name. Aliases should not be assumed anonymous.
3. **Origin and authority.** Represent which site has authority over an
   entity, and distinguish its authoritative state from copies held
   elsewhere. The schema and replication approach remain undecided.
4. **Centralized authorization.** Check the actor, role, circle membership,
   event membership, and relevant permissions consistently so remote actors
   can eventually be supported without bypassing the rules.
5. **Activity and audit.** Consider how changes, actors, timestamps, and
   delivery state can support auditing and future federation. Whether an
   append-only log or an outbox is needed is a later design decision.
6. **Deletion.** Consider how deletions and revocations could propagate,
   including whether tombstones are needed.
7. **Local references and shared links.** Store local media and internal
   references by identifier and resolve at read time. Explicitly shared
   links, including links to media, are URLs; they are not instructions to
   transfer or import files.
8. **Email addresses are install-local** and never part of any shared object.
9. **Visibility.** Model audiences and the surprise boundary explicitly,
   including owner-only, circle, event, install, and named-actor audiences.
10. **Versioning is explicit.** The application has a single source of truth
    for its version and build identifier, and the protocol has its own
    version when one exists. Manifest format, storage, and release tagging
    are future decisions.

## Federation roadmap

This is a direction, not a commitment, and nothing here ships in the first
Grotterie release. In particular, networks of multiple connected sites are
future considerations, not an initial-release implementation requirement.
See [multi-site scenarios](./network-scenarios.md) for the trust, privacy,
and topology questions that future design must address.

**Privacy constraints if federation is implemented:** site connections and
account links must be explicit and revocable; access is limited to the
authorized audience and permissions are not inherited transitively through
other sites. Any multi-hop route must be explicitly authorized at every hop,
with each intermediate site actively checking and approving the request;
an unavailable or outdated hop blocks the route unless a separate, valid
alternative route exists. Personal profile details are not shared by default;
gift surprises remain hidden from the recipient and known linked accounts
until the configured reveal; and shared media remains link-only, with access
controlled by its hosting site. These constraints do not require
implementing federation machinery in advance.

The pairing, scopes, linked-account presentation, trust levels, manifests,
and protocol choices below are candidate mechanisms for meeting those
constraints. They remain open to revision and should not be read as settled
product or implementation requirements.

### Candidate pairing and trust mechanism

- Installs connect only through an explicit **pairing**: a steward on each
  side exchanges a pairing code, which establishes mutual trust and exchanges
  public keys. There is no discovery and no open inbox.
- A pairing has **scopes** (for example: *chat and DMs*, *shared events*,
  *shared circles*, *wishlist sharing*, *directory*), chosen by each steward
  and revocable at any time. Revoking removes remote access and stops
  deliveries.
- Server-to-server messages are signed with the instance key and verified
  against the paired key. Replay protection with timestamps and nonces.
- Members of paired installs can become **remote contacts** through a
  connection request accepted by its recipient. Cross-install DMs and circle
  membership respect blocking. A steward can also block a whole remote install.
- Trust is not static: each side continuously evaluates its peer's software
  version and health, as described next.

### Candidate linked-account model

A person with accounts on different sites can explicitly link them as
identities controlled by the same person:

- The person must authenticate to each account and confirm the link on both
  sites. Site pairing and the applicable trust level and scopes are required;
  administrators cannot link another person's accounts on their behalf.
- Accounts remain separate. Linking does not merge profiles, wishlists,
  memberships, messages, credentials, or permissions, and it does not enable
  signing in to one site through the other. Each site remains responsible
  for its own account and data.
- Once confirmed, the fact that the accounts are linked is visible to members
  of the connected sites, subject to site scopes, access rules, and blocks.
  The confirmation screen must explain this audience before either account
  agrees. Linking deliberately discloses the association between the
  participating accounts, not their personal profile details.
- Members see only the federated aliases and site identities needed to
  identify the linked accounts, plus any profile fields the person explicitly
  chose to share. A site may forward the association only to its directly
  paired sites under the allowed scopes; a link does not create transitive
  trust or automatically pair further sites.
- Either account owner can unlink. Each participating site stops displaying
  the association, stops future sharing of it, and requests removal from
  connected sites. Offline sites must process revocation when they reconnect;
  unlinking cannot erase information already seen, saved, or independently
  retained elsewhere.
- Treat linked accounts as the same recipient when applying gift-surprise
  restrictions. Linking must not give an owner access to hidden items,
  claims, or discussions through another account. This protects known
  links, not undisclosed alternate accounts; unlinking and retained data
  require careful handling during technical design.

### Cross-site profile privacy

- Real name, birthday or celebration date, bio, avatar, circle memberships,
  and other personal profile details are not sent to connected sites by
  default, including in directories, linked-account displays, search,
  notifications, and API responses. Email addresses are never shared.
- Each person can explicitly choose which fields to share with which
  connected sites or audiences. Local profile settings do not opt a field in
  remotely. The interface should show the recipients and warn that
  information already delivered may have been copied. An opted-in avatar is
  shared as a link, never as a file between sites; viewing it still requires
  authentication of the requesting site and user, and authorization for
  both.
- A minimal federated identifier, user-chosen alias, and site identity can be
  shared when needed for an approved interaction or linked-account display.
  These identifiers and the visible account association can still reveal
  identity, particularly if an alias or domain contains a real name; the
  interface must warn users rather than promise anonymity.
- Posts, messages, event details, and links intentionally shared with an
  audience may themselves contain personal information. Profile defaults do
  not automatically remove information the user deliberately includes.
- Restricting a field stops future delivery and requests removal from
  connected sites, including on reconnection. Remote copies and information
  already seen cannot be guaranteed to disappear.

### Site-to-site API and link-only media

Every connection between sites uses a dedicated, versioned federation API,
including pairing, manifests, heartbeats, and content exchange. Sites do not
connect directly to each other's databases, storage, or internal services.
Pairing and initial manifest retrieval are bootstrap operations; subsequent
private requests require an authenticated paired site, an active scope, and
the applicable trust level. Connections use HTTPS.

The API is a strict boundary in both directions:

- Validate message types, allowed fields, formats, and size limits against
  versioned schemas; reject malformed or unexpected input. Never trust a
  peer's claimed identity, role, audience, or permissions without checking
  them locally.
- Authorize every operation and filter outbound data for its intended
  audience, including the gift-surprise boundary. Escape text at display and
  sanitize any supported rich content; do not execute remote content.
- Apply rate limits and log rejected requests without logging private message
  contents. Version compatibility and trust checks do not replace these
  controls.
- Exchange structured data and validated HTTP(S) links only. Reject file
  uploads, attachments, binary payloads, and files embedded in structured
  data. Do not fetch, proxy, cache, or replicate linked files as part of
  federation.

An upload belongs to and stays on the uploader's site. A member may share a
link to it, or to an externally hosted file, through the API. Following a
link is a separate user action: the hosting site must authenticate the
paired requesting site and the individual user, then authorize both against
its current access rules. A paired site acting alone is not enough, nor is
a link or media URL acting as a bearer credential. A link does not guarantee
availability, and the destination may learn the visitor's IP address. Links
are not rendered as automatic remote previews; site-to-site sharing never
bypasses the hosting site's permissions. The credential or handoff
mechanism (for example, a short-lived, narrowly scoped token) remains a
technical decision.

For candidate multi-hop access, every adjacent pair on the chosen route must
have an active trust relationship and explicitly allow the request to pass
through. Each intermediate site participates in checking the current
request; trust or user permissions are not inferred across the chain. The
hosting site must verify the authorized route and the individual user's
identity and access. If any hop is unavailable, outdated, or no longer
permits the request, that route fails closed; access is possible only through
another independently authorized route whose every hop is available and
current. After authorization, the hosting site sends the file directly to
the viewer. Intermediate sites do not relay, cache, or store the file bytes.
How the hosting site verifies the active route and user (including the
credentials or proof passed to the viewer) remains open, and must not expose
reusable credentials.

Future sharing controls may let the person sharing content set its maximum
route length, or let a site manager set a hop limit in the site-connection
settings. Count one hop for each site-to-site connection from the content's
hosting site to the viewer's site. A hop limit restricts which routes are
eligible; it does not grant trust or permission at any hop. Whether to offer
one or both controls, and how limits combine when both are set, remains open.
A conservative rule if both exist is to enforce the lower limit.

### Candidate site connections and version-aware trust

Installs behave like WordPress sites: each is independently run, each can be
updated at a different time, and a connection between two sites carries a
**trust level** that rises or falls with how well-maintained the peer is. The
intent is to keep the network safe without forcing every family to update on
the same day, and to give stewards a reason to stay current.

**Instance manifest.** Every install serves a small signed document at
an agreed well-known endpoint containing only non-personal facts: `instance_id`,
domain, public keys, application version, build identifier, protocol version,
supported capabilities, release channel, and when it last checked for updates.
It never contains member data.

**Heartbeat.** Paired installs exchange the manifest on a schedule (for
example daily) and whenever either side updates. A missing heartbeat is
treated as a health signal, not an error, so downtime and abandoned installs
are handled by the same mechanism.

**Release manifest.** To decide what "out of date" means, each install
periodically fetches a signed **release manifest** published by the project.
It lists the latest version per channel, the minimum supported version, and
security releases with a severity and a deadline. Versions are compared to
this manifest, not to the peer's own version, so a family that is behind does
not drag its peer's standing down. If an install cannot reach the manifest,
it keeps the last known copy and its own freshness decays like a heartbeat.

**Trust levels.** Each side derives a level for each connection
independently:

| Level | Condition | Effect |
|-------|-----------|--------|
| **Current** | Latest release, or within the supported window with no pending security release | All agreed scopes active |
| **Behind** | Missing a non-security release, or inside the grace period for a security release | All scopes stay active; stewards on both sides see a warning |
| **Outdated** | Past a security deadline, below the minimum supported version, or heartbeat stale beyond the grace period | Sensitive scopes suspended (see below); low-risk scopes continue; no new connections or circle memberships created |
| **Suspended** | Incompatible protocol version, invalid signature, or prolonged silence | Delivery paused; pairing and data are kept; resumes automatically once the peer returns to Behind or better |

Grace periods are tentative (for example 30 days for a regular release, 14
days for a security release, 72 hours for a critical one) and set by the
release manifest per release.

**Scope sensitivity.** Each federation scope declares the minimum trust level
it needs. Chat, DMs, and anything touching claims and gift discussions
require **Current** or **Behind**; shared events, profiles, and read-only
wishlists may continue at **Outdated**. The surprise boundary is therefore
never extended to a peer the install can no longer vouch for.

**No silent loss.** Messages and activities for a restricted connection are
queued with an expiry and delivered once the level recovers. The UI shows
per-contact and per-chat banners ("Aunt May's site is out of date; messages
are waiting") and tells the peer's stewards what is limiting them and how to
fix it, through the protocol and on their dashboard.

**Steward overrides.** A steward can accept a lower level for a specific
connection (for example, a relative who is slow to update). The override is
local to the side that makes it, requires acknowledging the risk, expires
(default 30 days), and cannot re-enable the scopes that handle the surprise
boundary.

**Honest limits.** A reported version is a claim, not proof; a malicious peer
can lie about it. Version checks protect against honest neglect (unpatched
vulnerabilities, drifting protocol versions), not against a hostile steward,
which is why pairing remains a steward decision based on personal trust.
Forks and custom builds are allowed: an unrecognized build identifier is
shown as **custom** and follows a steward-chosen policy (default:
treat as the nearest declared base version).

**Staying current.** The steward dashboard shows the install's own level,
available updates, and pending security releases, much like a WordPress admin
screen. The intended Ansible update flow deploys a version selected on the
operator's machine. A future update check needs a release and verification
process; optional automatic patch updates require separate design, including
backup, migration, and recovery behavior.

### Surprise boundary across installs

Surprises are the hardest federation problem, so the rule is explicit:

- The **home install of the event** (the origin) is authoritative for
  claims and gift discussions on that event's items.
- Before an applicable reveal, claims, discussions, and surprise gift
  additions are never replicated to the wishlist owner's site or any
  known linked account's site if it is a separate site from the event's
  origin, even when other eligible participants use that site. Other sites
  receive them only if their members are in the audience. If the origin also
  hosts the owner's account or a linked account, it must store the data to
  coordinate gifts but must not expose it to either account before the
  reveal.
- Ordinary visible item data (name, price, and links, including image links)
  is sent to the owner's install and to other participants' installs as
  needed. Surprise gift additions follow the stricter rule above. Image files
  are not transferred.
- Reveal is an event on the origin instance; only then is hidden content
  made available to the owner or replicated to their separate site. An event
  explicitly configured for immediate visibility has no surprise boundary
  for those claims and discussions.
- The honest limit is trust in the paired instances' stewards: an install
  steward can read their own database. The pairing screen should state this
  and recommend pairing only with installs run by people the family trusts.

### Protocol choice (to be decided)

- **Option A: custom minimal signed-JSON protocol.** Smallest scope, designed
  around invite-only, scoped trust, and the surprise boundary. No external
  interoperability.
- **Option B: ActivityPub with a Grotterie vocabulary.** Interoperates with
  existing tooling for posts and chat-like content but fits private,
  scoped, audience-limited content and hidden claims awkwardly, and is
  larger to implement and secure.

Recommendation: start with Option A built on the data rules above, keep
object shapes close to ActivityStreams so an ActivityPub bridge for posts
remains possible.

### Federation phases

1. **Federation preparation (when planned):** decide the data and protocol
   details, site identity and keys, activity delivery, handle format, version
   checks, signed releases, and instance manifest.
2. **Pairing and remote contacts:** steward pairing, scopes, heartbeat and
   version-aware trust levels, privacy-preserving remote profiles, linked
   accounts, cross-install connection requests, DMs.
3. **Shared events and gatherings:** invite remote contacts to events with the
   surprise boundary; RSVPs and event chat across installs.
4. **Shared circles and media links:** circle membership and posts across
   installs, with links to media hosted on its owner's site and no file
   replication.
5. **Network of installs:** consider steward-approved, hop-by-hop access
   routes through trusted peers and migration of an account between installs.
   No trust or permission is inherited along a route; every intermediate
   site must approve each request, and media bytes go directly from the
   hosting site to the viewer. See
   [multi-site scenarios](./network-scenarios.md).

## Optional import from an existing wishlist application

Grotterie is an independent product; the first release starts fresh and does
not migrate data from the earlier Wishlist application. This does not exclude
copying items between wishlists within Grotterie. An external importer for
existing users, groups, events, wishlists, images, claims, discussions, or
notifications is a possible future project, not a first-release feature.

Any importer needs an explicit source-specific mapping and opt-in migration
plan. It must preserve access and surprise boundaries, leave uploaded files
on their owner-controlled site, preserve data needed for recovery, and be
tested against a restorable backup. Whether and how accounts, invitations,
and event visibility map to Grotterie is undecided.

## Rollout

The initial release is phases 1–4. It includes core personal and event
wishlists and surprise gift coordination; those are not deferred until after
the initial release. Managed accounts are not part of the initial release:
the foundations phase reserves the role concept, while guardian workflows and
managed-account support belong to Family extras.

1. **Foundations:** stable local account and content identities, policies,
   roles (steward/member/guest),
   invitation-only sign-up, and the infrastructure needed for real-time chat.
2. **Chat:** DMs, multi-person chats, event chats with the core capabilities.
3. **Circles:** circles with chat, posts, and media.
4. **Events and gifting:** install-wide events, holidays, RSVPs, birthdays,
   gatherings, personal and event wishlists, imports, claims, discussions,
   participant-added surprise gifts, and reveal settings.
5. **Family extras:** gift pooling, notes, thank-yous, managed accounts and
   their guardian controls.
6. **Possible future federation**, informed by real use and the separate
   federation considerations above.

## Open questions

- Which application stack and real-time transport best support a small,
  maintainable self-hosted deployment?
- What is the right guardian model for managed accounts (disclosure, age
  transition to a full account)?
- Which federation protocol (Option A or B), and what is the minimum viable
  scope for the first pairing release?
- How should account portability work if a family splits an install in two?
- How should surprise restrictions remain effective when linked accounts are
  unlinked or a site is offline, without exposing hidden coordination?
- Who publishes and signs the release manifest, and how is it verified for
  installs that cannot reach it?
- What grace periods and protocol compatibility window (for example current
  and previous protocol version) are right for families who update rarely?
- How should forks and custom builds be identified and treated?
- Should a steward be able to see how far behind a peer is, or only its trust
  level?
- Which GIF provider, if any, should be available locally? Federation shares
  only GIF links, not GIF files or previews.
- How will a media request prove both the paired requesting site's identity
  and the individual user's identity and permissions to the hosting site?
  Decide how credentials are scoped, expired, and revoked, and whether the
  viewer or their home site fetches the media; a media link alone must not
  grant access.
- What are sensible default storage quotas and backup expectations for media
  heavy installs?

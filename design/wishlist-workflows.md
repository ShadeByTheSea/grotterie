# Grotterie wishlist and event workflows

Status: product design, not implemented. These workflows carry forward the
useful functionality and design thinking of the earlier Wishlist application
without requiring its code, database, or technology.

The [main design](./README.md) defines Grotterie's privacy and governance:
an invite-only family-and-friends community with host-led circles, not an
open public network or a voting-based governance system. Its site-to-site
API exchanges links, not uploaded files. Specific numerical limits and UI
details below are starting points from the earlier application, not evidence
that Grotterie is already implemented.

## Personal wishlists

- Members can create multiple named personal wishlists with optional
  descriptions, edit them, archive or unarchive them, and delete them.
  Archived wishlists can be included in the owner's listing. Archiving
  suspends all share-link access; unarchiving restores the saved sharing
  audience unless the owner revokes or changes it.
- A wishlist is private by default. Owners can also choose to share one via
  a link, choosing per wishlist whether access requires a signed-in,
  owner-selected account or is read-only for anyone with the link.
  Account-only access is the default. Before enabling no-account access, warn
  the owner that anyone with the link can view the wishlist and may forward
  the link. This is not public discovery and does not grant access to other
  content. Links must be revocable; revocation cannot erase information
  already seen or copied.
- Shared views present the wishlist and its items, including product links
  and permitted images. They do not give visitors editing rights or
  automatically expose gift claims and private discussions.
- Wishlist pages include an activity history for supported changes. The
  earlier product supported filtering by action and user; preserve the useful
  history and filtering without exposing surprise coordination to the owner.

## Wishlist items

- Owners can add, edit, and delete items. Items support a name, rich-text
  description with preview, product URL, expected price, minimum and maximum
  prices, and a priority: *Nice to have*, *Would love*, *Really want*, or
  *Top priority*.
- Support up to five uploaded images per item and any number of image links,
  with previews, plus optionally labeled HTTP(S) product or related links.
  Support up to ten product or related links per item. The earlier upload
  limit was 10 MB per image; set the actual file-size limit during technical
  design. Uploads remain on the uploader's site; connected sites receive
  links only, never the files. To display a protected image from another site, that
  site's host must authenticate and authorize both the paired site and the
  individual user; a link alone grants no access.
- Users can search items and sort by priority, date added, name, or price.
  Default to highest priority first, with newest items first as a tie-breaker.
  Paginate or otherwise keep large lists usable.
- Support quick-adding Amazon items from product URLs, extracting names from
  supported URL paths and cleaning URLs. This is a convenience alongside
  ordinary manual item creation, not a required external integration.
- Event, wishlist, and item forms retain drafts for up to seven days.
  Uploaded files are not retained in drafts. Clear a draft after successful
  submission or when the user explicitly discards it.

## Event wishlists and imports

- Participants have a separate wishlist for an event. The previous workflow
  created it automatically when a person joined; members could browse
  accessible event wishlists, and only the owner could change their own
  requested items. Preserve that workflow unless event-specific visibility
  settings narrow it. Eligible participants may add surprise gifts as
  described below. An event can limit wishlist visibility to event members or
  to the owner. With owner-only visibility, requested items are visible only
  to their owner; other eligible participants cannot edit those items. The
  event organizer decides per event whether eligible participants may add
  surprise gifts when visibility is owner-only. If allowed, participant-added
  gifts appear in the same list with a distinct label, and remain available
  to eligible event participants other than the recipient, subject to the
  event's reveal setting.
- Owners can import selected items from their personal wishlists or other
  owned event wishlists, including past events. Imports create independent
  copies: later edits do not change the source, and claims and gift
  discussions do not carry over. Copy all supported item fields faithfully.
- If an owner leaves or is removed from an event, archive their event
  wishlist rather than deleting it. They can still access their own archived
  wishlist through their personal archive, but this does not restore access
  to the event or its other content. Hidden claims and discussions remain
  subject to the event's reveal rules; other participants' access continues
  to follow event membership and wishlist visibility.
- Event wishlists also follow the event's archive and unarchive lifecycle.
- A new birthday or unbirthday wishlist starts empty; the owner can import
  items rather than having past lists copied automatically.

## Gift coordination and surprise

- Eligible participants other than the recipient can claim or unclaim items
  and use threaded item-specific discussions and replies. Authors can manage
  their own comments. A claimed item can have a visual indicator for people
  authorized to see it.
- By default, the recipient cannot see claims, claimants, discussion content,
  or counts that reveal private coordination. Enforce this in every relevant
  response and notification, not only in the interface, including for any
  known linked accounts belonging to the recipient.
- Multiple claims are allowed. Show a warning to the person claiming an
  already-claimed item and notify the other claimants without notifying the
  recipient about hidden coordination.
- An event can explicitly choose at creation to show claims and discussions
  to the recipient immediately or to reveal both after the event. A later
  reveal can occur at event end, at a chosen date and time, or when the
  organizer triggers it. Warn participants when claiming, posting, or
  replying if their contribution will become visible to the recipient.
  All-day event end means the end of its event date in its time zone.
  Archiving an event does not reveal hidden gifts or discussions; the
  configured reveal still governs.
- Shared personal wishlist pages are separate from event gift coordination;
  their sharing link must not grant access to private claims or discussions.
  Across sites the stricter audience and link-only rules in the main design
  apply.

### Gifts not originally requested

- When the event organizer allows it, an eligible event participant other
  than the recipient can add an item for a gift they obtained that is not on
  the recipient's event wishlist. It appears in the same list with a clear
  participant-added label, so it is not mistaken for something the owner
  requested. Other eligible participants can see it and who added it. Adding
  it automatically records its contributor as the claimant; it is not
  available for other participants to claim or unclaim as an unclaimed
  requested item. Only the contributor can edit or remove it; an organizer
  may remove one only through an explicit moderation action. All eligible
  event participants except the recipient may discuss it; discussions follow
  the event's reveal setting and remain hidden from the recipient until then.
- The recipient's visibility follows the event's existing gift-coordination
  setting: a hidden addition is shown when claims and discussions are
  revealed; if the event has no reveal, it stays hidden. If the event was
  explicitly configured for immediate visibility, the addition is visible
  immediately. The participant-added label and contributor attribution
  persist after reveal. Explain the applicable visibility before the
  participant adds it.
- During the surprise period, do not expose the item or its existence to the
  recipient or their known linked accounts through the wishlist, item counts,
  history, search, calendar, notifications, shared pages, or API responses.
  The federation surprise boundary also applies to the complete item and its
  metadata. Other participants' access remains subject to event membership
  and blocking.
## Events, invitations, and circles

- Events have a name, date, optional description, and optional start and end
  times. Untimed events are all-day. An organizer can edit event details,
  invite individuals or circles, review membership and invitations, remove
  members, and archive or unarchive an event. Organizers can also delete
  events; any event organizer or a steward can restore a deletion within 30
  days, after which the event is removed from the active site. Deleting an
  event does not delete individual event wishlists; each is linked from both
  the event and its owner's archive. Deleting the event removes its live link
  from each wishlist and adds a "Deleted event" tag; restoring it restores
  the link and removes the tag. Deletion does not reveal hidden gift claims
  or discussions; the configured reveal still governs. The event chat is
  read-only in participants' archived event history while the event is
  deleted. During the 30-day recovery window, each participant may save a
  space-efficient copy to their own archive; saved copies remain after the
  event is removed, while unsaved history is removed. Restoring the event
  reactivates its original chat for current members; saved personal copies
  remain read-only. Notify current event members when the event is deleted
  or restored.
- Direct invitations can be accepted or declined. Members can leave. Event
  join links follow the circle-link rule: the organizer chooses at creation
  whether existing, signed-in install accounts can join immediately or must
  request approval. The choice is fixed for that link; changing it requires
  creating a new one. Visitors without accounts must use invitation-only
  account registration and then request to join; the link cannot bypass
  approval. Site stewards are notified when someone registers through an
  event or circle invitation. Grotterie's install-wide events are visible to
  non-guest members; they are not public internet discovery.
- Circles are reusable sets of people who can be invited together. Their
  host-led governance and membership rules are in the main design. Deleting a
  circle should not silently delete past events.

## Calendar and search

- Provide a calendar with month, week, day, and agenda views of events the
  user may access. Distinguish all-day and timed events; selecting an event
  opens it, and selecting a date can start event creation with that date.
- Search accessible events, wishlists, and items. Support content-type
  selection, archived results, event filtering for wishlists and items, and
  event date ranges. Paginate results. Begin text search after one character.
- Calendar and search must honor membership, invitation, event visibility,
  blocks, archive state, and the surprise boundary. Birthday-event owners can
  choose whether an invite-only event appears in search and on calendars for
  the owner, invitees, and participants. By default, the owner and invited
  participants can find it; it is never public discovery.

## Birthdays and gatherings

- Users can opt into automatic invite-only birthday or unbirthday events,
  choose an alternative celebration date, and edit dates and times. Events
  start all-day. They can select individuals and circles for recurring
  invitations and decide whether people joining a circle later are invited.
- Each holiday can support both gift wishlists and shared contribution
  gatherings. Hiding a holiday in the event list does not automatically hide
  its chats; chat visibility can be configured separately.
- Each user chooses whether to create the upcoming event immediately when
  enabling the feature or wait until their next birthday or chosen
  unbirthday celebration date. Subsequent events are created on the
  applicable celebration date. Invitees can be removed to remove their
  access.
- A gathering can have a name, description, date and time, location,
  participants, invitations, RSVP states, organizer controls, a dedicated
  chat, and a shared contribution list. It can follow circle membership or
  invite individuals, including members of a selected circle.
- Circle members included automatically can respond *not going* without
  leaving the circle or losing gathering access. RSVP states are *going*,
  *maybe*, *not going*, and *no response*. Regular event organizers can
  enable or disable RSVPs.
- Participants can claim contributions; all participants can see claimants
  and their RSVP status. Multiple claims are allowed. An item counts as
  unclaimed until at least one claimant is *going*. When someone claims an
  item or changes to *going*, notify the other claimants.
- All participants can add items to circle-based lists by default; the
  circle host can remove or hide items with a warning and restrict who can
  add them. For other lists, the organizer chooses who can add items.

## Notifications and account lifecycle

- Provide in-app notifications for relevant event changes, member removal,
  invitations and responses, discussion replies, and multiple claims. Users
  can see unread status and dismiss notifications individually or together.
  Notification content and links must respect current access and surprises.
- The earlier product offered account deletion, event ownership transfer,
  and discussion-author anonymization, with an unresolved conflict between
  wishlist archiving and deletion cascades. In Grotterie, confirmed account
  deletion starts a seven-day grace period. The former member can cancel or
  extend deletion by seven days at a time, repeating extensions before each
  deadline. Personal wishlists are archived and inaccessible to other
  members during the grace period. If deletion is not canceled before the
  final period expires, the wishlists are removed
  from the active site. An older site backup may still contain them.
  Birthday/unbirthday and other
  personal events are archived; active regular events transfer to a
  co-organizer or a member designated by a steward. Hosted circles transfer
  to a co-host or a steward-designated member; if none remain, archive the
  circle. Existing wishlist and event discussion comments remain, but their
  author is anonymized with a generic label such as "Deleted user." Messages
  authored by the deleted member remain with generic attribution while their
  event, circle, or chat is active. If that parent is already archived, or is
  archived later, delete the message body and retain only a generic
  deleted-message placeholder. Account-deletion and archive processing must
  apply this rule to archived events, circles, and chats.

## Known lessons and decisions still needed

- Earlier private-event link requests had an approval-boundary discrepancy;
  joining must not bypass the intended approver.
- Earlier event removal and voluntary leaving handled wishlist archiving
  differently. In Grotterie, both actions archive the wishlist; its owner
  retains access through their personal archive, not through the event.
- Earlier imports did not faithfully copy current price fields and could
  omit archived sources; test the actual supported fields and source lists.
- Earlier calendar archive handling and some notification messages and
  navigation were inconsistent; verify them as user-visible workflows.
- Set uploaded-image size limits during technical design; decide whether any
  other legacy conveniences beyond Amazon URL quick-add belong in the release.
